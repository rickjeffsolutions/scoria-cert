# ScoriaCert
> VAAC bulletins meet flight plans so your dispatchers can stop refreshing volcano websites at 3am

ScoriaCert ingests real-time Volcanic Ash Advisory Centre bulletins from all nine global VAACs and cross-references them against filed IFR flight plans to auto-generate impact assessments and reroute compliance certificates in under 90 seconds. It handles multi-jurisdiction airspace authority notifications, maintains a cryptographically-signed audit trail for insurance subrogation, and integrates directly with ACARS uplink systems so crews get reroute clearance before ATC even picks up the phone. This is what Eyjafjallajökull should have taught everyone to build in 2010 but somehow nobody did.

## Features
- Real-time ingestion of SIGMET and VAAC bulletins across all nine global advisory centres with sub-minute latency
- Cross-references active flight plans against ash cloud polygons using a proprietary spatial diffusion model tuned across 4,700 historical eruption events
- Auto-generates reroute compliance certificates formatted for EASA, FAA, CAAC, and 14 additional airspace authorities
- Cryptographically-signed audit trail with full chain-of-custody metadata for insurance subrogation and liability proceedings
- Direct ACARS uplink integration — crews receive amended clearances before the phone rings

## Supported Integrations
ARINC DirectLink, Eurocontrol B2B API, Jeppesen FliteDeck, SITA AirLink, OpsControl Pro, FlightAware Firehose, NebulaRoute, SkyLedger, ForeFlight Business, NavBlue Airports, VaultBase Compliance, ClearSky Notam

## Architecture
ScoriaCert runs as a set of independently deployable microservices orchestrated via Kubernetes, with each VAAC feed handled by its own stateless ingestion worker that publishes parsed bulletin events to a Kafka topic. Spatial intersection logic runs in a Rust service that pulls flight plan geometry from MongoDB, which made sense at the time and honestly still does. Certificates are assembled by a signing service that holds keys in HashiCorp Vault and writes the final audit records to Redis for long-term archival and compliance queries. The whole stack cold-starts in under 40 seconds and I have never once been paged for an outage I didn't cause myself.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.