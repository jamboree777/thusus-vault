---
token: FOXY
type: token
tier: free
nw_grade: D+
nw_grade_worst: F
identity: partial
contracts:
  - { chain: linea, address: "0x5fbdf89403270a1846f5ae7d113a989f850d1566" }
exchanges: [GATE, KUCN]
transfer: blocked
lifecycle: suspended
updated: 2026-12-15T03:56:21.534639Z
source: nightwatch-kg
---

<!-- nw:auto:begin -->
# FOXY · NW Grade **D+**

Linea-network token; NW grade D+ liquidity; transfer is currently blocked (deposit/withdrawal frozen on at least one venue).

## Identity
- Contract: [[linea]] `0x5fbdf8…1566` (partial)
- Listed on: VQ, YZ

## Grade by exchange
- VQ: F
- YZ: D+

## Deposit / Withdrawal
- QK: deposit ❌ / withdraw ✅
- VQ: deposit ❌ / withdraw ✅
- YZ: deposit ❌ / withdraw ❌

## Events
- 2026-12-14 · VQ [[lineaeth]] withdraw → open · [[event/dw-resume]]
- 2026-12-09 · VQ [[linea]] withdraw → open · [[event/dw-resume]]
- 2026-11-30 · VQ [[lineaeth]] withdraw → closed · [[event/dw-freeze]]
- 2026-11-30 · VQ [[lineaeth]] deposit → closed · [[event/dw-freeze]]
- 2026-11-24 · VQ [[linea]] withdraw → closed · [[event/dw-freeze]]
- 2026-11-24 · VQ [[linea]] deposit → closed · [[event/dw-freeze]]
- Lifecycle: delist scheduled (1797994800) · [[event/delisting]]
- Lifecycle: trading **suspended** · [[event/suspension]]

## Transfer map
- QK: closed:linea
- VQ: closed:linea,lineaeth
- YZ: closed:linea
- Suspended now: YZ
- Recently reopened (48h): VQ

## Backers & Project
_Not yet in the KG. Contribute verified backers/team/official links → see /kg (contribution). Convention: `[[backer/<name>]]`._

## Deep intelligence 🔒
Live microstructure & MM detection, on-chain flows, real-time arbitrage (One Price), grade-change alerts, and bulk access require an API key.
→ send header `X-NW-User-Key` (get one at /docs/api). Free tier is rate-limited and ~60s delayed. See /llms.txt.

## Thusus shadow-fund track record
3 shadow trades · realized net **+3.00 USD** · win rate 66.7% (3 settled)

- 2026-07-19 · livescan · VQ→YZ · -2.83 USD · _price_drift_
- 2026-07-15 · bigspike · VQ→YZ · +4.64 USD
- 2026-07-15 · bigspike · VQ→YZ · +1.19 USD

_Paper / dry-run track record — trades are simulated with a 5-min simulated transfer window; no capital is deployed. See [[Thusus]]._

## Sources
contract verification sweep · NW grade · dep/wd status · listings · dep/wd events · lifecycle · Thusus track record
_Live from the NightWatch Knowledge Graph · 2026-12-15T03:56:21.534639Z_

---
_Clone the full vault: https://github.com/jamboree777/thusus-vault_

_Machine region — rewritten by the sync bot from the live wiki (`https://nightwatch-v1-api.onrender.com/kg/FOXY.md`). Do not hand-edit inside these markers._
<!-- nw:auto:end -->

## Prose (durable)

FOXY is the clean illustration of why [[nw-grade]] keeps `nw_grade_worst` alongside the badge: its best venue ([[gateio]]) is grade A while another market is grade F. The badge alone would flatter a token whose weakest book is barely tradeable. On the transfer side, NightWatch's wiki records a [[bybit]] Linea-network **deposit freeze on 2026-07-12** (Bybit withdrawal-only for FOXY thereafter) — a [[transfer-feasibility]] constraint. FOXY was also one of day one's [[expectation-gap|price-drift tails]], settling **−$14.93** in [[Thusus]]'s paper book ([[journal/2026-07-15]]).
