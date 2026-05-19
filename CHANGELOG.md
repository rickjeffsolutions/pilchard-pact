# CHANGELOG

All notable changes to PilchardPact will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-02

- Hotfix for the VMS position aggregation bug that was causing vessel tracks to desynch from landing declaration timestamps when a trip crossed midnight UTC (#1337). No idea how this survived testing for so long.
- Fixed quota balance going briefly negative on the UI when a cooperative swap was pending confirmation from the FAO webhook — purely cosmetic but looked terrifying
- Minor fixes

---

## [2.4.0] - 2026-03-18

- Added support for anchovy sub-quota partitioning within cooperative pools, which apparently a lot of users needed and I just assumed the workaround was fine (#892). It was not fine.
- Reworked the landing declaration submission flow to validate against the current FAO zone catch limits before allowing submission rather than after — this is the whole point of the app honestly, embarrassing it took this long
- Inter-cooperative swap requests now show estimated remaining quota in both fleets in real time during the negotiation step, pulling live from the FAO database hook
- Performance improvements

---

## [2.3.2] - 2026-01-09

- Patched a rounding error in mackerel quota calculations that was truncating allocations at the third decimal place (#441). Small numbers, but they add up over a season and the Spanish cooperative reps were rightfully annoyed
- VMS integration now handles the case where a vessel drops off AIS for more than 4 hours — previously this just silently stalled the catch tracking dashboard until someone refreshed

---

## [2.2.0] - 2025-08-24

- First proper release with multi-cooperative support — you can now manage quota allocations across up to 12 cooperatives under a single fleet operator account, which required basically gutting and rebuilding the quota ledger internals
- Added sardine catch reporting for GSA 17 and GSA 23 zones after several requests; was only doing GSA 16 before which I realize in retrospect was pretty limited coverage for a Med-focused tool (#731)
- Improved error messages when FAO database hooks time out so it's at least obvious what's happening instead of just spinning forever
- Real-time quota balance now updates on swap confirmation rather than requiring a manual refresh. Should have always worked this way.