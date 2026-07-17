# SolderChain API Reference

**Version:** 2.3.1 (or 2.3.2? check CHANGELOG, Reza updated it last tuesday and didn't tell anyone)
**Base URL:** `https://api.solderchain.io/v2`
**Last updated:** 2026-07-08

> NOTE: v1 endpoints are deprecated as of March and will be tombstoned EOQ. Stop using `/v1/bom/upload`, I'm serious. Looking at you, the Göteborg integration.

---

## Authentication

All requests require a bearer token in the `Authorization` header. Get your token from the dashboard or bother Fatima in #platform-ops.

```
Authorization: Bearer <your_token>
```

Internal services use the service account key. DO NOT rotate this without telling me first (last time someone rotated it on a Friday and we lost 4 hours):

```
X-Internal-Key: sc_int_8f3kP9xQmR2tL6wN4vB7yJ0dA5hC1gE
```

<!-- TODO: migrate all internal callers to mTLS by Q3 — JIRA-4412, blocked since May -->

---

## BOM Ingestion

### `POST /bom/ingest`

Upload a Bill of Materials for parsing, normalization, and conflict detection.

**Supports:** CSV, Excel (.xlsx), Altium BOM exports, KiCad netlist-adjacent garbage (see note below)

**Request**

```
Content-Type: multipart/form-data
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | binary | yes | The BOM file |
| `project_id` | string | yes | Your project UUID |
| `vendor_hint` | string | no | Preferred vendor context (`digikey`, `mouser`, `lcsc`, `jlcpcb`) — we try to guess but we're wrong ~30% of the time on LCSC |
| `strict_mode` | bool | no | Default false. If true, rejects rows with ambiguous MPNs instead of flagging them |
| `currency` | string | no | Default `USD`. We support `EUR`, `JPY`, `CNY`, `INR` — GBP is coming, JIRA-5103 |

**Response 200**

```json
{
  "ingestion_id": "bom_7f3a9c12e4b8d601",
  "status": "processing",
  "row_count": 142,
  "flagged_rows": 7,
  "estimated_completion_ms": 3400,
  "warnings": [
    "3 rows contain EOL components (see /bom/{id}/flags)",
    "Vendor hint 'lcsc' overridden for 11 rows — no LCSC stock found"
  ]
}
```

**Response 422**

```json
{
  "error": "parse_failure",
  "detail": "Could not detect MPN column. Tried: MPN, Part Number, Mfr Part No, PN, 型号. Add header or pass column_map.",
  "hint": "Use /bom/detect-columns first if you're not sure what your export looks like"
}
```

> 注意: KiCad BOM exports before version 7.0 are cursed. We do our best. If you see phantom components it's not us, it's the netlist. CR-2291 tracks a proper fix.

---

### `GET /bom/{ingestion_id}`

Poll for ingestion status. Yes I know we should have websockets. No I have not had time. #1089.

**Path params**

| Param | Description |
|-------|-------------|
| `ingestion_id` | The ID returned from `POST /bom/ingest` |

**Response**

```json
{
  "ingestion_id": "bom_7f3a9c12e4b8d601",
  "status": "complete",
  "project_id": "proj_abc123",
  "row_count": 142,
  "resolved_count": 135,
  "flagged_count": 7,
  "compliance_summary": {
    "rohs_violations": 2,
    "reach_substances": 1,
    "conflict_minerals_exposure": "low"
  },
  "created_at": "2026-07-08T01:47:22Z",
  "completed_at": "2026-07-08T01:47:26Z"
}
```

Status values: `processing`, `complete`, `failed`, `partial` (partial means we gave up on some rows — check flags)

---

### `GET /bom/{ingestion_id}/flags`

Returns the rows we couldn't fully resolve. Paginated because sometimes it's a lot.

**Query params**

| Param | Default | Description |
|-------|---------|-------------|
| `page` | 1 | — |
| `per_page` | 50 | Max 200 |
| `severity` | `all` | Filter: `warning`, `error`, `info` |
| `flag_type` | — | Filter by type (see below) |

**Flag types**

- `eol` — End of life per manufacturer announcement
- `lifecycle_risk` — NRFND or production discontinuation warning, usually 6-18mo horizon
- `mpn_ambiguous` — Multiple MPNs match, we picked the most likely one but you should check
- `no_stock` — Zero inventory across all tracked distributors
- `rohs_noncompliant` — выводит красным в UI, treat this seriously
- `reach_svhc` — SVHC substance on candidate list as of last ECHA update (we sync monthly, lag is possible)
- `counterfeit_risk` — sourced from suspicious distributor pattern, see CR-1884

---

### `DELETE /bom/{ingestion_id}`

Deletes the ingestion and all associated flags. Irreversible. We don't soft-delete here, ask Dmitri why, he made that call.

---

## Compliance Queries

### `GET /compliance/check`

Point query for a single component. Good for lookups from your own UI or internal tools.

**Query params**

| Param | Required | Description |
|-------|----------|-------------|
| `mpn` | yes* | Manufacturer part number |
| `mfr` | no | Manufacturer name (helps disambiguate — TI vs Texas Instruments still trips us up sometimes) |
| `standard` | no | Comma-separated: `rohs3`, `reach`, `prop65`, `conflict_minerals`, `pfas`. Default: all |

*or pass `cas` for substance-level queries. MPN + CAS in the same request is undefined behavior, don't do it.

**Response**

```json
{
  "mpn": "GRM188R71H104KA93D",
  "mfr": "Murata",
  "standards": {
    "rohs3": {
      "status": "compliant",
      "cert_date": "2024-03-01",
      "source": "manufacturer_declaration",
      "confidence": 0.97
    },
    "reach": {
      "status": "compliant",
      "svhc_substances": [],
      "last_checked": "2026-06-01"
    },
    "conflict_minerals": {
      "status": "declared_drc_free",
      "cmrt_version": "6.2",
      "filing_year": 2025
    }
  },
  "data_age_days": 47,
  "stale": false
}
```

`confidence` below 0.7 means we're interpolating from similar parts or parent families. You should verify manually. I tried to get Yuki to add a warning banner in the dashboard for this but apparently it's "not a sprint priority" — fine whatever.

---

### `POST /compliance/batch`

Same as above but for up to 500 parts. Don't send 500 at once during EU business hours or Helge will email me again.

**Request body**

```json
{
  "parts": [
    { "mpn": "GRM188R71H104KA93D", "mfr": "Murata" },
    { "mpn": "RC0402FR-0710KL", "mfr": "Yageo" }
  ],
  "standard": "rohs3,reach"
}
```

**Response**

Array of the same objects as single-check, plus `"mpn"` echoed back for correlation. Unknown parts get `"status": "not_found"` — we don't 404 the whole batch for one miss.

Rate limit: 10 batch requests/min per token. If you need more, talk to us. This is not a technical limit, it's because our compliance data provider charges per lookup and Nadia almost had a heart attack last month when she saw the bill.

---

### `GET /compliance/substance/{cas_number}`

Lookup a specific substance by CAS number. Useful if you're doing material-level reporting.

<!-- TODO: add EU POPs regulation substances to this endpoint, Lars asked in Feb and I keep forgetting — add it after the PFAS sprint wraps -->

---

## Supplier Registry

### `GET /suppliers`

List all suppliers in your org's approved registry.

**Query params**

| Param | Description |
|-------|-------------|
| `region` | ISO 3166-1 alpha-2 or comma-separated list |
| `category` | `passive`, `active`, `connector`, `pcb_fab`, `ems` |
| `status` | `approved`, `pending`, `suspended`, `watchlist` |
| `q` | Free text search on name, alias, or DUNS |

---

### `GET /suppliers/{supplier_id}`

Full supplier profile including risk scores, compliance certifications, and audit history.

```json
{
  "id": "sup_8b3d9f2a",
  "name": "Shenzhen Quantek Electronics Co., Ltd.",
  "aliases": ["Quantek", "深圳全特电子"],
  "duns": "556-847-001",
  "region": "CN",
  "status": "approved",
  "risk": {
    "overall_score": 34,
    "geopolitical": 61,
    "financial_stability": 22,
    "quality_history": 18,
    "last_assessed": "2026-04-15"
  },
  "certifications": ["ISO9001:2015", "IATF16949", "IECQ QC 080000"],
  "audit": {
    "last_audit": "2025-11-03",
    "next_scheduled": "2026-11-01",
    "finding_count": 2,
    "critical_findings": 0
  }
}
```

Risk scores are 0-100, higher = worse. The geopolitical scoring model is... look, it is what it is. We're using a third-party dataset and I don't fully agree with some of the weightings. JIRA-3887.

---

### `POST /suppliers/{supplier_id}/watchlist`

Add a supplier to your watchlist for monitoring. You'll get webhook events when their risk score changes or new compliance issues surface.

**Body**

```json
{
  "reason": "Flagged by procurement team — see Slack thread 2026-05-22",
  "alert_threshold": 50,
  "notify_email": "procurement@yourco.com"
}
```

---

### `GET /suppliers/{supplier_id}/alternatives`

Returns ranked alternative suppliers for the same component categories. Powered by our matching index which is okay but not great. Marius keeps promising a better model.

**Query params**

| Param | Description |
|-------|-------------|
| `max_results` | Default 10, max 50 |
| `region_preference` | Bias toward specific regions (`EU`, `USMCA`, `ASEAN`) |
| `exclude_watchlist` | Default true |

---

## Webhooks

Register at `POST /webhooks`. Events we fire:

- `bom.ingestion.complete`
- `bom.ingestion.failed`
- `compliance.regulation_update` — fired when a regulation we track has a material change (ECHA SVHC updates, RoHS amendments, etc.)
- `supplier.risk_score_change`
- `supplier.certification_expired`
- `component.eol_announced`
- `component.stock_critical` — when tracked MPNs drop below your configured threshold

Webhook secret is SHA-256 HMAC, computed over the raw body with `X-SolderChain-Timestamp` prepended. Verify this. Björn did not verify this in the Göteborg integration. That was a bad week.

```
X-SolderChain-Signature: sha256=<hex>
X-SolderChain-Timestamp: 1720396847
X-SolderChain-Event: bom.ingestion.complete
```

---

## Errors

We try to be consistent. Try.

| Code | Meaning |
|------|---------|
| 400 | Bad request — check your params |
| 401 | Missing or invalid auth token |
| 403 | Token valid but doesn't have permission for this action |
| 404 | Not found — if you're sure it exists, it might be a tenant isolation issue, ping platform |
| 422 | Validation error — response body will tell you what's wrong |
| 429 | Rate limited. Back off exponentially please |
| 500 | Our fault. Check status.solderchain.io first, then #incidents |
| 503 | Compliance data provider is probably down again. It happens. |

Error bodies always look like:

```json
{
  "error": "snake_case_code",
  "detail": "Human readable. Hopefully.",
  "request_id": "req_c7f2a19b4e"
}
```

Include `request_id` in any support request. Without it we can't find anything in the logs, Sumo Logic search is not great.

---

## SDKs

- Python: `pip install solderchain` — maintained, mostly
- TypeScript: `npm install @solderchain/sdk` — maintained, Yuki owns it
- Go: `go get github.com/solderchain/go-client` — 8 months behind, sorry, no bandwidth

---

## Changelog (recent)

**2.3.1** — Fixed a bug where PFAS screening was silently skipped for components with no CAS data. This was bad. Sorry. It's fixed.

**2.3.0** — Added `conflict_minerals` to compliance check. CMRT parsing is still rough on v6.0 files, use v6.2 if you can.

**2.2.8** — Batch compliance endpoint now returns partial results instead of 500ing if one lookup fails.

**2.2.x** — various supplier registry improvements I don't remember, it's in the git log

---

*questions → #api-support in Slack or open a ticket. don't email me directly, I'm not monitoring it well right now*