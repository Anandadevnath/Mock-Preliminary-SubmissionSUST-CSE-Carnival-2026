# QueueStorm Triage

> A rules-based support ticket classifier that decides case type, severity, owning team, and writes a one-sentence agent summary — in milliseconds, with zero external API calls.

Built for the **SUST CSE Carnival 2026 · Codex Hackathon** as a mock preliminary submission.

---

## Highlights

- **Fast** — `< 30s` response time (typical: tens of ms)
- **Bilingual** — English and Bangla keyword bundles
- **Safe by construction** — summary builder can never ask a customer to share an OTP, PIN, or card number
- **Zero dependencies at runtime** — no LLM, no external API calls, no secrets required
- **Deterministic** — same input always returns the same triage decision

---

## What it does

Given a raw customer message from a fintech support inbox, the classifier returns:

| Field | Type | Example |
|---|---|---|
| `case_type` | enum | `wrong_transfer`, `payment_failed`, `refund_request`, `phishing_or_social_engineering`, `other` |
| `severity` | enum | `low`, `medium`, `high`, `critical` |
| `department` | enum | `customer_support`, `dispute_resolution`, `payments_ops`, `fraud_risk` |
| `agent_summary` | string | 1–2 sentence neutral summary |
| `human_review_required` | boolean | Always `true` for `critical` or phishing cases |
| `confidence` | number | Score in `[0.5, 0.95]` |

---

## Quick start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to use the live demo, or call the API directly:

```bash
curl -X POST http://localhost:3000/api/sort-ticket \
  -H "content-type: application/json" \
  -d '{
    "ticket_id": "T-001",
    "channel": "app",
    "locale": "en",
    "message": "I sent 5000 taka to a wrong number this morning"
  }'
```

**Response**

```json
{
  "ticket_id": "T-001",
  "case_type": "wrong_transfer",
  "severity": "high",
  "department": "dispute_resolution",
  "agent_summary": "Customer reports sending money to a wrong recipient involving 5000 taka.",
  "human_review_required": false,
  "confidence": 0.68
}
```

---

## Architecture

```
app/
├── api/
│   ├── sort-ticket/route.js   # POST /api/sort-ticket — triage endpoint
│   └── health/route.js        # GET  /api/health     — liveness probe
├── dashboard/                  # Auth-gated dashboard (separate app surface)
└── page.js                     # Landing page + live demo

lib/
└── triage/
    ├── classifier.js           # Pure rules-based classifier (no I/O)
    ├── constants.js            # CASE_TYPES, SEVERITIES, DEPARTMENTS enums
    ├── keywords.js             # English + Bangla keyword bundles
    └── summary.js              # Agent summary builder with safety scrubber

scripts/
├── test-triage.mjs             # Unit tests (no server)
└── test-integration.mjs        # Integration tests (boots prod server)
```

### Classification order

The classifier checks case types in a strict priority order. The first match wins:

1. **Phishing / social engineering** → `critical` → `fraud_risk` (always human review)
2. **Wrong transfer** → `high` → `dispute_resolution`
3. **Payment failed** → `high` → `payments_ops`
4. **Refund request** → `low` / `medium` / `high` depending on urgency and escalation cues
5. **Other** → `low` → `customer_support`

### Confidence scoring

Confidence in `[0.5, 0.95]` is derived from the number of unique keyword hits in the matched bundle, with a small boost for keyword overlap across bundles:

```js
base       = 0.6 + Math.min(hitCount, 4) * 0.08     // 0.68, 0.76, 0.84, 0.92
overlap    = Math.min(overlap, 2) * 0.02
confidence = min(0.95, base + overlap)
```

Capped at `0.95` so we never report "perfect" certainty.

### Safety guarantee

The summary builder has three layers of defense to ensure it can never ask a customer for credentials:

1. **Neutral templates** — no request verbs (`share`, `send`, `tell me your`) start any sentence
2. **Per-sentence scrubber** — any sentence that matches a credential-request pattern is rewritten
3. **Whole-string guard** — final regex check; if anything dangerous remains, the summary is replaced with a safe fallback

Tested against 8 known phishing patterns in `scripts/test-triage.mjs`.

---

## API

### `POST /api/sort-ticket`

Public endpoint. Must respond within 30s. No auth required unless `QUEUE_STORM_API_KEY` is set in `.env`, in which case pass it as `x-api-key`.

**Request body**

| Field | Type | Required | Notes |
|---|---|---|---|
| `ticket_id` | string | yes | 1–120 chars |
| `message` | string | yes | 1–4000 chars |
| `channel` | enum | no | `app` \| `sms` \| `call_center` \| `merchant_portal` |
| `locale` | enum | no | `bn` \| `en` \| `mixed` |

**Responses**

| Status | Body |
|---|---|
| `200` | Triage decision (see schema above) |
| `400` | `{ error, field }` — validation failure |
| `500` | `{ error, details }` — internal failure |

### `GET /api/health`

Lightweight liveness probe. No DB calls, no I/O.

```json
{ "status": "ok", "service": "queue-storm-triage", "version": "1.0.0", "timestamp": "..." }
```

---

## Configuration

Copy `.env.example` to `.env` and fill in the values you need:

```bash
cp .env.example .env
```

| Variable | Required | Purpose |
|---|---|---|
| `QUEUE_STORM_API_KEY` | optional | If set, requires `x-api-key` header on `/api/sort-ticket` |
| `NODE_ENV` | optional | `production` recommended |
| `PORT` | optional | Defaults to `3000` |
| `NEXT_PUBLIC_APP_URL` | optional | Public URL for the app |

---

## Testing

```bash
npm test                # unit + integration
npm run test:unit       # classifier + summary unit tests only (fast)
npm run test:triage     # alias for test:unit
npm run test:integration # boots Next.js prod server and hits endpoints
```

Unit tests cover:

- Constant enum values match the spec
- Each of the 5 sample cases routes correctly
- Phishing always overrides other matches
- Refund escalation bumps severity to `high`
- Bangla keyword bundles work
- Summary never contains a credential-request phrase (8 adversarial inputs)

---

## Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
- **UI**: React 19, Tailwind CSS v4
- **Validation**: [Zod](https://zod.dev/)
- **Runtime**: Node.js
- **Tests**: Node built-in `node:test`

---

## Notes

- The classifier is **pure** — no I/O, no LLM, no random behavior. Given the same input, it always returns the same output.
- Keyword matching uses word-boundary regex for ASCII tokens and substring match for Bangla tokens (since `\b` does not work on non-ASCII characters).
- All confidence values are clamped to `[0.5, 0.95]` so we never report zero or full certainty.
- The `human_review_required` flag is forced `true` whenever `severity === "critical"` OR `case_type === "phishing_or_social_engineering"`, regardless of what the classifier reports.

---

## License

MIT