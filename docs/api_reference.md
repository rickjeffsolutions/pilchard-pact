# PilchardPact Public API — v0.9.1 (mostly stable, don't prod the swap endpoints)

last updated: 2026-05-19, probably wrong in places. Marek if you're reading this, the `/declarations` section is still missing the multipart example, I know, I know — CR-2291

Base URL: `https://api.pilchardpact.eu/v1`

Auth: Bearer token in header. `Authorization: Bearer <your_token>`. Tokens from the dashboard, ask Fatima if you can't find the settings page, it moved again.

---

## Authentication

All endpoints require a valid bearer token scoped to your flag state. Cross-flag requests need an explicit `delegation_scope` claim — see the trust framework doc (which I haven't written yet, sorry).

```
Authorization: Bearer pp_tok_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8
```

---

## Quota

### GET /quota/{species}/{vessel_id}

Returns the remaining quota allocation for a vessel for the current fishing year. Species codes follow FAO 3-alpha. Vessel IDs are the EU CFR number.

**Path parameters**

| param | type | notes |
|---|---|---|
| species | string | e.g. `ANE`, `SAR`, `PIL` — pilchard obviously |
| vessel_id | string | CFR format: `{flag}{9chars}` |

**Query parameters**

| param | type | default | notes |
|---|---|---|---|
| year | integer | current | fishing year, Jan–Dec for most flag states, Jun–May for PT (don't ask) |
| unit | string | `kg` | `kg` or `tonnes` — tonnes just divides by 1000, not magic |

**Example request**

```
GET /quota/PIL/ESP123456789?unit=tonnes
Authorization: Bearer pp_tok_...
```

**Example response**

```json
{
  "vessel_id": "ESP123456789",
  "species": "PIL",
  "year": 2026,
  "allocated_kg": 480000,
  "landed_kg": 211340,
  "remaining_kg": 268660,
  "remaining_tonnes": 268.66,
  "freeze_flag": false,
  "last_updated": "2026-05-18T22:14:09Z"
}
```

`freeze_flag: true` means a control authority has frozen the quota pending inspection. You can read but not swap. We had three of these last month. No, I can't tell you whose.

**Errors**

- `404` — vessel not in registry. Check the CFR. It's almost always a trailing space.
- `403` — your token isn't scoped to that flag state
- `422` — year is in the future or before 2024 (we don't have older data, this isn't ICES)

---

### GET /quota/{species}/fleet

Aggregate quota position for your whole fleet. Same params as above minus `vessel_id`. Handy for the dashboard charts Yusuf keeps asking about.

Response shape same as above but `vessel_id` is null and counts are summed. There's also a `vessel_breakdown` array if you pass `?breakdown=true` — it's just an array of the per-vessel responses. Intentionally undocumented for now because the pagination is broken. JIRA-8827.

---

## Swaps

iniciación de intercambio de cuota. This is the complicated bit.

### POST /swaps/initiate

Propose a quota swap between two vessels. Both must be registered in PilchardPact. Counterparty has 72 hours to accept before the offer expires (configurable per flag state — some have 48h MCS requirements, check the `constraints` endpoint).

**Request body** (application/json)

```json
{
  "offer": {
    "vessel_id": "ESP123456789",
    "species": "PIL",
    "amount_kg": 50000
  },
  "request": {
    "vessel_id": "MAR987654321",
    "species": "ANE",
    "amount_kg": 35000
  },
  "notes": "seasonal arrangement per verbal agreement Agadir May 2026",
  "notify_email": "skipper@empresa-pesquera.es"
}
```

Cross-species swaps are allowed if your flag state's national allocation plan permits it. Most do for ANE↔PIL. Tuna is completely separate, don't even try.

**Response**

```json
{
  "swap_id": "swp_7f3a9b2c1d4e5f6a",
  "status": "pending_counterparty",
  "expires_at": "2026-05-22T14:30:00Z",
  "offer_vessel": "ESP123456789",
  "request_vessel": "MAR987654321",
  "created_at": "2026-05-19T14:30:00Z"
}
```

**Errors**

- `409` — insufficient quota on offer vessel. Check `/quota` first.
- `403` — cross-flag swaps disabled for your account (contact us)
- `422` — species code invalid, or amount is 0, or you tried to swap with yourself (yes, someone tried)

### GET /swaps/{swap_id}

Check status of a swap. Statuses: `pending_counterparty`, `accepted`, `rejected`, `expired`, `cancelled`, `completed`. `completed` means both ledgers updated. Do not poll this more than once per minute please, Tomás — #441

### POST /swaps/{swap_id}/cancel

Cancel a pending swap you initiated. Can't cancel after counterparty accepted. Body can be empty.

---

## Landing Declarations

declarazione di sbarco. The paperwork we're replacing.

### POST /declarations/submit

Submit a landing declaration. This replaces the paper DCP form (finally). Required within 2 hours of landing in most jurisdictions; check `constraints` for your port.

**Request body**

```json
{
  "vessel_id": "ITA456789012",
  "port_locode": "ITAOI",
  "landing_datetime": "2026-05-19T06:45:00Z",
  "catches": [
    {
      "species": "SAR",
      "fao_area": "37.1.3",
      "gear_code": "PS",
      "live_weight_kg": 12400,
      "presentation": "WHL"
    },
    {
      "species": "ANE",
      "fao_area": "37.1.3",
      "gear_code": "PS",
      "live_weight_kg": 3200,
      "presentation": "WHL"
    }
  ],
  "buyer_registration": "IT-FISH-BUY-00421",
  "first_sale_price_eur": 18600.00
}
```

`gear_code` is ISSCFG. `presentation` is FAO presentation code. `fao_area` needs to be the specific sub-area, not just `37` — the validator rejects top-level codes, this took me two days to figure out because the error message was useless. Fixed now (the message, not the requirement).

`first_sale_price_eur` is optional but some flag state authorities require it for their own extractions. If in doubt, include it. Omitting it generates a warning in the response, not an error.

**Response**

```json
{
  "declaration_id": "dcl_2e8f1a9b3c5d7e0f",
  "status": "accepted",
  "quota_deducted": true,
  "warnings": [],
  "submitted_at": "2026-05-19T07:02:44Z",
  "pdf_url": "https://api.pilchardpact.eu/v1/declarations/dcl_2e8f1a9b3c5d7e0f/pdf"
}
```

`quota_deducted: false` means the species isn't quota-managed for your vessel (SAR is unregulated in some zones). The catch is still recorded.

### GET /declarations/{declaration_id}

Fetch a submitted declaration. Includes the full catch detail and the `pdf_url` for the official document. PDF is generated async — if it's not ready yet you'll get `pdf_url: null` and a `pdf_status: "generating"` field. Usually ready within 30 seconds, call back then.

### GET /declarations

List declarations for your fleet. Filterable:

| param | notes |
|---|---|
| vessel_id | filter to one vessel |
| species | filter by species |
| from / to | ISO8601 dates, landing_datetime range |
| status | `accepted`, `under_review`, `rejected` |
| page / per_page | default 50, max 200 |

---

## Constraints

### GET /constraints

Returns the regulatory constraints applicable to your account — swap windows, declaration deadlines, allowed species pairs for cross-species swaps, etc. Response is big and weird, I'll document it properly when it stops changing. For now just call it and read the JSON, it's self-explanatory mostly.

---

## Rate Limits

100 req/min per token. 429 if exceeded, Retry-After header included. The swap endpoints count double toward the limit. Don't ask why, it was a decision made at 1am and now it's in the SLA — Marek знает почем.

---

## Webhooks

Not documented here yet. See `docs/webhooks.md` when it exists. TODO: write it before the Ancona demo (May 28?? ask Yusuf about the date)

---

## Changelog

**v0.9.1** — added `freeze_flag` to quota responses, fixed the 422 message on declarations, Tomas stopped shouting

**v0.9.0** — swap endpoints went live, cross-species support, MAR flag state added

**v0.8.x** — internal only, don't reference these version numbers publicly