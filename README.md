# PilchardPact
> Mediterranean small pelagic quota trading and catch documentation, finally not on paper

PilchardPact is the only serious quota management platform built specifically for sardine, anchovy, and mackerel fleets operating in the Mediterranean. It handles EU quota allocations, inter-cooperative swaps, and landing declarations in real time — connected live to FAO catch databases and vessel monitoring systems so your balance is never a guess. This is the software that should have existed a decade ago.

## Features
- Real-time quota balance tracking synced against FAO catch records before nets hit the water
- Inter-cooperative quota swap engine supporting up to 340 concurrent bilateral trade agreements
- Vessel monitoring system integration with automatic geofence triggers on zone entry and exit
- Full landing declaration lifecycle from draft to submission — compliant with EU Regulation 1224/2009
- Audit trail that would have saved my uncle's license. That's the whole point.

## Supported Integrations
FAO FishFinder API, VesselFinder AIS, ClipperData, EU FLUX Messaging Framework, OceanLedger, TideBase, PoseidonVMS, Salesforce (for cooperative CRM), PortClearance Pro, MarineSync, AquaVault, EuroFish Registry

## Architecture
PilchardPact is built as a set of loosely coupled microservices — quota ledger, swap engine, VMS listener, and declaration renderer — all communicating over an internal event bus. The catch ledger runs on MongoDB because the document model maps cleanly onto heterogeneous species declarations across different flag states. Session state and inter-service coordination are handled by Redis, which also serves as the long-term audit store. The frontend is a lean server-rendered application; there is no Electron app, there is no React sprawl, and it deploys as a single compose stack you can run on a €20/month VPS.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.