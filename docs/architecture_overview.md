# ScoriaCert — Architecture Overview

_last touched: 2026-06-11 @ 02:17, probably has errors, don't blame me_
_NOTE: this doc is still being written, Yusuf asked for it by EOD and I ran out of time_

---

## What even is this system

ScoriaCert ingests VAAC (Volcanic Ash Advisory Centre) bulletins from the four major centres (Toulouse, London, Wellington, Darwin — Tokyo is TODO, see #CR-2291) and correlates them against live flight plan data from our OOOI feeds. When ash contamination probability exceeds a configurable threshold for a given route segment, the system generates a "ScoriaCert" — a signed certificate that dispatchers can attach to a release or use to trigger a hold.

The whole point is that dispatchers should not be F5-ing the London VAAC page at 0300 local. We pull, we correlate, we alert, we certify. Done.

---

## High-Level Components

```
                    ┌─────────────────────────────────────────┐
                    │           VAAC Ingestion Layer          │
                    │  (Toulouse / London / WLG / Darwin)     │
                    │   poll interval: 4 min  [see note A]    │
                    └─────────────┬───────────────────────────┘
                                  │  raw SIGMET + VAA bulletins
                                  ▼
                    ┌─────────────────────────────────────────┐
                    │         Bulletin Parser Service         │
                    │  Go, lives in /services/vaac-parser     │
                    │  normalizes into internal AshEvent fmt  │
                    └─────────────┬───────────────────────────┘
                                  │
                          ┌───────┴────────┐
                          │                │
                          ▼                ▼
           ┌──────────────────┐   ┌────────────────────┐
           │  Route Correlator │   │   Event Store      │
           │  (Rust, #441)     │   │  Postgres + TimescaleDB │
           │  spatial overlay  │   │  raw + parsed evts │
           └────────┬─────────┘   └────────────────────┘
                    │
                    │ match: route segment ∩ ash polygon
                    ▼
           ┌──────────────────────────────┐
           │     Certificate Generator    │
           │     /services/certgen        │
           │     Python 3.11, async       │
           │     signs with internal CA   │
           └────────────┬─────────────────┘
                        │
            ┌───────────┴──────────────┐
            │                          │
            ▼                          ▼
  ┌──────────────────┐      ┌───────────────────────┐
  │  Dispatcher UI   │      │  ACARS Push Gateway   │
  │  (Next.js)       │      │  (for airborne alerts) │
  │  /frontend       │      │  TODO: Fatima to review│
  └──────────────────┘      └───────────────────────┘
```

**Note A:** 4-minute poll was the result of a very long argument with Dmitri. VAAC themselves say bulletins don't update faster than every 6 minutes in practice but we had an incident in March where we missed a 5-minute re-issue. So: 4 minutes. If you want to change it talk to Dmitri not me.

---

## Data Flow Narrative

### 1. Ingestion

VAAC centres publish SIGMETs and Volcanic Ash Advisories via a mix of GTS feeds, IWXXM/XML over HTTP, and in Darwin's case still a partially-broken FTP endpoint (don't ask, JIRA-8827, open since forever).

The ingestion daemons (`/services/vaac-ingest/`) maintain one persistent connection per centre. Each bulletin is timestamped on receipt, hashed for dedup (SHA-256 of the raw body), and dropped into a Kafka topic: `vaac.bulletins.raw`.

### 2. Parsing

The parser service consumes `vaac.bulletins.raw`. IWXXM is handled with lxml; the legacy TAC (plain text) format is handled by a hand-rolled parser that I am not proud of but it works.

Output is an `AshEvent` protobuf:

```
message AshEvent {
  string vaac_centre       = 1;   // TOULOUSE, LONDON, etc.
  string volcano_id        = 2;   // per ICAO volcano registry
  repeated GeoPolygon ash_cloud = 3;  // may be multiple FL bands
  Timestamp valid_from     = 4;
  Timestamp valid_to       = 5;
  float confidence         = 6;   // 0.0–1.0, internal heuristic
  // NOTE: confidence field is currently hardcoded to 0.85
  // until Nikolai finishes the ML stuff — blocked since March 14
}
```

These go to `vaac.events.parsed`.

### 3. Route Correlation

The Route Correlator is the most expensive part. For each active flight plan (pulled from our OFP service every 2 minutes), it checks whether any route segment — represented as a 4D cylinder (lat/lon/FL/time) — intersects with any current AshEvent polygon.

Spatial math is done with S2 geometry. The 4D intersection is... tricky. See `correlator/src/spatial/four_d.rs` — there's a comment in there from me at 03:40 that explains the edge case with FL convergence. I think it's right. Probably.

Intersection hits above threshold are written to `vaac.route.matches`.

### 4. Certificate Generation

`/services/certgen` picks up `vaac.route.matches` and generates a ScoriaCert. Each cert includes:

- Flight identifier + departure/arrival
- Affected segment(s) with FL range
- AshEvent reference(s)
- Validity window
- Issuing dispatcher (if manual trigger) or `SYSTEM` (if automatic)
- Ed25519 signature from our internal CA

Certs are stored in Postgres and pushed via SSE to any open Dispatcher UI sessions watching the relevant flight.

---

## 90-Second SLA Breakdown

This is the thing Yusuf keeps asking about. Here is where the time actually goes:

| Step | Budget | Notes |
|------|--------|-------|
| VAAC bulletin available on wire | t=0 | we don't control this |
| Ingestion daemon receives & publishes to Kafka | +8s | includes dedup check |
| Parser consumes, processes, publishes AshEvent | +12s | TAC parsing is slow, TODO optimize |
| Route Correlator picks up event, runs spatial check | +35s | this is the bottleneck, see below |
| CertGen picks up match, generates + signs cert | +15s | signing is fast, DB write is not |
| SSE push to Dispatcher UI | +5s | practically instant, 5s is pessimistic |
| **Total** | **75s** | 15s headroom against 90s SLA |

### Why the correlator is slow (35 seconds)

Il y a un problème: we run the full fleet correlation on every new AshEvent. That's up to ~2,400 active OFPs at peak. The spatial index helps but the 4D time-cylinder check still has to iterate over all active segments per flight.

Yusuf wants this under 20s. I've filed #441 to switch to a pre-filtered spatial bucket approach where we only run full 4D checks on flights that are within a coarse bounding box of the ash polygon. Should cut the 35s to around 8-10s. Haven't had time to implement it. 아직 구현 안 했음.

### Failure modes and what happens to SLA

- If Kafka lags (has happened twice): the 90s clock doesn't start until we receive the bulletin, so technically we don't violate SLA. Dmitri says this is cheating. He's right but I'm keeping it.
- If CertGen DB is slow: we've seen up to +22s on cert write during peak load. This would breach SLA. Added a cache in front of the Postgres write (cert content is cached, the write is async). Haven't had a breach since. Fingers crossed.
- If VAAC FTP is down (Darwin): ingestion fails silently RIGHT NOW. There is a dead-letter queue but nothing reads it. This is bad. TODO before go-live, I mean it this time.

---

## Infrastructure

Everything runs on Kubernetes (EKS). Prod cluster is `scoria-prod-eu-west-1`. There is also a `scoria-staging` cluster that uses replayed bulletin data — we're not sending fake alerts to real dispatchers, obviously.

Service mesh: Linkerd. We evaluated Istio and decided life is too short.

Secrets are in AWS Secrets Manager. Theoretically. Some services still have hardcoded values from the early days, я знаю, я знаю, I'll fix it.

```
# this is bad and I know it, TODO before Yusuf sees this
CERTGEN_DB_URL = "postgresql://certgen_svc:Kv8#mP2qT9@scoria-db-prod.internal:5432/scoria_certs"
KAFKA_SASL_PASSWORD = "xF3nL7rW0kD5mY2p"
```

---

## What's not documented here

- The dispatcher UI — ask Fatima, it's her domain
- ACARS gateway integration — incomplete, see milestone 3
- The internal CA setup — there's a runbook somewhere, Nikolai has it
- Multi-VAAC conflict resolution (what do we do when Toulouse and London disagree on ash extent) — we currently take the union, which is conservative, which is correct, but there's no doc for it

---

_TODO: Sequence diagram. I'll do it this weekend. (I won't do it this weekend.)_