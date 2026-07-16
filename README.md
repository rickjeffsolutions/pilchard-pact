# PilchardPact

<!-- last touched: 2025-11-03, fixing the hook count that's been wrong since day one — see #GH-312 -->

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![FAO v3 API](https://img.shields.io/badge/FAO%20API-v3%20compliant-0066cc)
![License](https://img.shields.io/badge/license-EUPL--1.2-blue)
![Integrations](https://img.shields.io/badge/data%20sources-7-orange)

Distributed quota management and vessel telemetry aggregation for North Atlantic small-pelagic fisheries. Originally scoped for pilchard/sardine fleets operating under ICES advisory zones, now extended (finally) to cover sprat operations after about eight months of Hendrik asking me to add it.

---

## What This Does

PilchardPact pulls catch reporting, vessel position data, and quota allocation feeds from multiple upstream sources and reconciles them into a single audit-ready ledger. The reconciliation engine runs nightly or on-demand via webhook trigger.

Designed for use by quota brokers, port authorities, and national fisheries management offices. Not a consumer product. Will not work without valid data-sharing agreements with the upstream federations.

---

## Supported Fleet Types

- Pilchard / European sardine (*Sardina pilchardus*)
- Anchovy (*Engraulis encrasicolus*)
- **Sprat (*Sprattus sprattus*)** — added in v0.9, finally stable as of v0.11.2
- Atlantic mackerel (partial, quotas only, no VMS integration yet — TODO: finish before Q2, ask Renata about the CFPO data format)

---

## External Data Sources (7)

<!-- this was 4 in the original README and stayed wrong for almost a year, #GH-312 -->

| # | Source | Type | Notes |
|---|--------|------|-------|
| 1 | ICES Catch Statistics Portal | REST/JSON | Primary quota reference |
| 2 | EU FLUX/FLUX-FMC bridge | XML over FTP | legacy format, don't touch the parser |
| 3 | Norwegian Directorate of Fisheries (Fiskeridirektoratet) | REST | sprat + mackerel zones |
| 4 | VMS Aggregation Hub (POSEIDON-II) | WebSocket stream | real-time vessel positions |
| 5 | FAO FishFinder v3 API | REST/JSON | species metadata, quota classifications — **v3 compliance badge earned 2025-09** |
| 6 | Danish AgriFish Agency feed | CSV over SFTP | added for sprat, slightly cursed format |
| 7 | MarineTraffic Enterprise API | REST | fallback positioning when POSEIDON drops, which is often |

---

## Vessel Monitoring Hooks

**Corrected count: 14 hooks** (the README said 6 since the initial commit, that was wrong, it's been 14 since v0.4 — I have no idea how nobody caught this, including me)

Hooks fire on:
- Zone boundary crossing
- Quota threshold breach (configurable, default 85%)
- Unreported haul detection (heuristic, see below)
- AIS signal loss > 40 minutes in active fishing zone
- ... and 10 others documented in `docs/hooks.md`

---

## ML Quota Forecasting — ⚠️ EXPERIMENTAL

> **Status: do not use in production decisions.** Seriously.

There is now a forecasting module (`/forecasting/`) that attempts to predict quota exhaustion dates per fleet segment using historical catch rates and seasonal models. It works okay on pilchard data (3+ years of training data) but the sprat model is basically guessing right now.

- Training pipeline: `make train-forecast`
- Inference: runs automatically if `ENABLE_FORECAST_EXPERIMENTAL=true` is set
- Output goes into the dashboard as a greyed-out "projected" column
- Accuracy on holdout set: ~71% within 7 days for pilchard, ~54% for sprat (not great, мне нужно больше данных)
- Do not present these numbers to regulators. I mean it.

TODO: get Priya to review the feature engineering before we even think about calling this stable.

---

## Setup

```bash
git clone https://github.com/yourorg/pilchard-pact
cd pilchard-pact
cp .env.example .env
# fill in your API keys, ICES token, MarineTraffic key etc.
docker compose up -d
```

Requires Docker 24+, or bare-metal with Go 1.22 and PostgreSQL 15. The FLUX/FMC bridge needs Java 11 for the XML parser, je sais c'est nul, legacy is legacy.

---

## Configuration

See `config/README.md` for full reference. The most important env vars:

| Variable | Description |
|----------|-------------|
| `ICES_API_TOKEN` | ICES portal token |
| `FAO_V3_KEY` | FAO FishFinder v3 key (v2 keys will NOT work) |
| `POSEIDON_WS_URL` | WebSocket endpoint for VMS stream |
| `ENABLE_FORECAST_EXPERIMENTAL` | Set `true` to enable ML forecasting (at your own risk) |
| `SPRAT_ZONES` | Comma-separated ICES zone codes for sprat fleet filtering |

---

## Known Issues

- POSEIDON-II stream drops silently about once a week on Tuesdays for some reason (#GH-287, open since March, no response from the vendor)
- The Danish AgriFish CSV parser chokes on umlauts in vessel names. Workaround in place but it's gross.
- Sprat zone ICES 3a crossing events fire twice occasionally. Not data loss, just noisy logs. Fix in progress.

---

## License

EUPL-1.2. See `LICENSE`.