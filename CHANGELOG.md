# CHANGELOG

All notable changes to ScoriaCert are documented here.

---

## [2.4.1] - 2026-05-30

- Patched edge case where concurrent VAAC bulletin ingestion from Tokyo and Wellington would occasionally deadlock the cross-reference pipeline during high-activity events; was causing the 90-second SLA to blow out to ~4 minutes (#1337)
- Fixed audit trail signature verification failing silently when the cert chain included intermediate CAs from certain European airspace authorities (#441)
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Rewrote the ACARS uplink retry logic — crews were sometimes getting duplicate reroute clearances when the initial transmission landed in a marginal VHF window, which is a bad look (#892)
- Added support for Montreal and Darwin VAACs bringing total coverage to all nine; honestly should have been there from the start but the bulletin schema differences were a headache
- Multi-jurisdiction notification sequencing now respects Eurocontrol NM priority ordering when flight plans cross more than three FIRs simultaneously (#1337)
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Emergency patch for a regression introduced in 2.3.1 where ash concentration threshold parsing was dropping the SI unit suffix on certain SIGMET formats — affected impact assessments were coming out optimistic, which is the exact opposite of what you want (#441)
- Tightened up the insurance subrogation export format after a customer's underwriter flagged missing waypoint timestamps in the signed PDF trail

---

## [2.2.0] - 2025-09-17

- Overhauled the IFR flight plan ingestion layer to handle ICAO 2012 field 18 extended route strings properly; the old parser was quietly truncating anything past the first IFPUV validation marker (#892)
- Reroute compliance certificates now include a cryptographically-signed diff between original and amended route, specifically because someone in legal asked for it after a subrogation dispute went sideways
- Bumped the bulletin polling interval from 90s to 45s for the North Atlantic and European VAACs given how much traffic runs through those regions
- Performance improvements