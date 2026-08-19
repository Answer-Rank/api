# AnswerRank API

The HTTP API for [AnswerRank](https://answerrank.so), the platform that measures whether AI assistants recommend a brand and shows what to change.

This API powers the [WordPress plugin](https://answerrank.so/wordpress-plugin), the Zapier integration, and any tool you build yourself.

- **Base URL:** `https://answerrank.so`
- **Format:** JSON over HTTPS
- **Auth:** bearer API key on every request
- Support: support@answerrank.so

---

## Authentication

Every request carries an API key in the `Authorization` header.

```
Authorization: Bearer ar_your_key_here
Accept: application/json
```

Create a key inside AnswerRank: open the app sidebar and click **Connect to MCP**. Keys begin with `ar_` and require an active paid plan.

A key is scoped to one account and grants access to that account's brands and analyses only.

### Testing a key

```bash
curl https://answerrank.so/api/v1/brands \
  -H "Authorization: Bearer ar_your_key_here"
```

A valid key returns `200` with your brands. Any invalid, missing, or malformed key returns `401`.

---

## Concepts

| Term | Meaning |
|---|---|
| **Brand** | A tracked company. Called a project inside the app. Can be your own brand or a competitor you study. |
| **Analysis** | One complete measurement run for a brand. Called a run in some endpoints. |
| **Answer Share** | The fraction of measured buyer questions where an AI answer names the brand. A frequency between 0 and 1, not a rank. |
| **AnswerRank Score** | A weighted 0 to 100 score across six pillars: presence, standing, trust, sourcing, readiness, framing. |
| **Credit** | One analysis. Reads are free; starting an analysis spends one credit. |

---

## Endpoints

Two groups exist. The `/api/v1` group is brand-shaped and resolves each brand's latest completed analysis for you. The `/v1` group is the underlying resource API and returns bare arrays, which suits polling integrations.

### List brands

```
GET /api/v1/brands
```

```json
{
  "brands": [
    {
      "id": "proj_abc123",
      "name": "Acme",
      "kind": "own",
      "domain": "acme.com",
      "category": "project management software",
      "latest_run_id": "run_xyz789"
    }
  ]
}
```

`kind` is `own` or `competitor`. A `latest_run_id` of `null` means the brand has no completed analysis yet.

The same data is available as a bare array at `GET /v1/projects`, which is easier to consume in tools that expect a top-level list.

### Content opportunities for a brand

```
GET /api/v1/brands/{brand_id}/content-opportunities
```

Buyer questions with real demand that the brand does not answer well. Resolves the brand's latest completed analysis automatically.

```json
{
  "opportunities": [
    {
      "id": "copp_123",
      "topic": "best mold test kit for basements",
      "keywords": ["best mold test kit for basements"],
      "reason": "A comparison page for basement specific kits. currently won by RivalCo",
      "priority": 82,
      "volume": null,
      "intent": "transactional",
      "format": "comparison",
      "difficulty": 35,
      "demand_signal": 0.7
    }
  ]
}
```

`priority` runs 0 to 100, highest first. `volume` is always `null`: exact query volumes for AI assistants do not exist, and inventing a number would be dishonest.

**First call is slow.** Opportunities are generated on the first request for an analysis and can take around 30 seconds. Results persist, so a retry returns immediately.

### Score for a brand

```
GET /api/v1/brands/{brand_id}/score
```

The latest analysis for that brand.

```json
{
  "runId": "run_xyz789",
  "answerShare": 0.58,
  "answerRankScore": 62,
  "promptCount": 24,
  "sampleCount": 3,
  "presenceByEngine": [{ "engine": "...", "share": 0.62 }],
  "pillars": [
    { "pillar": "presence", "value": 58, "locked": false },
    { "pillar": "standing", "value": 66, "locked": false },
    { "pillar": "trust", "value": 71, "locked": false },
    { "pillar": "sourcing", "value": 8, "locked": false },
    { "pillar": "readiness", "value": 100, "locked": false },
    { "pillar": "framing", "value": 62, "locked": false }
  ],
  "mindshare": [
    { "brand": "Acme", "answerShare": 0.58, "mentionCount": 14, "isYou": true },
    { "brand": "RivalCo", "answerShare": 0.42, "mentionCount": 10, "isYou": false }
  ],
  "mindshareLocked": false,
  "hiddenCompetitorCount": 0
}
```

A pillar with `locked: true` had no evidence available on that run. That is not a zero.

### List analyses

```
GET /v1/runs
```

The 20 most recent analyses across all brands, newest first, as a bare array. Ideal for polling.

```json
[
  {
    "id": "run_xyz789",
    "projectId": "proj_abc123",
    "brand": "Acme",
    "topic": "project management for agencies",
    "status": "complete",
    "answerShare": 0.58,
    "answerRankScore": 62,
    "createdAt": "2026-08-19T10:18:00.000Z",
    "completedAt": "2026-08-19T10:24:00.000Z"
  }
]
```

`status` is `queued`, `running`, `complete`, or `failed`. An analysis appears here as soon as it starts, so filter on `status === "complete"` before treating it as a result.

### One analysis and its results

```
GET /v1/runs/{run_id}
GET /v1/runs/{run_id}/score
GET /v1/runs/{run_id}/opportunities
GET /v1/runs/{run_id}/content-opportunities
GET /v1/runs/{run_id}/sources
GET /v1/runs/{run_id}/communities
GET /v1/runs/{run_id}/fixes
```

| Path | Returns |
|---|---|
| (root) | The analysis itself: status, stage, engines, timestamps |
| `/score` | Answer Share, the six pillars, per engine presence, mindshare |
| `/opportunities` | High demand questions the brand is absent from, with the competitor winning each |
| `/content-opportunities` | Long tail topics to publish |
| `/sources` | Third party domains cited for the category, flagged with whether the brand appears |
| `/communities` | Forum threads the answers cited, by platform |
| `/fixes` | The ranked action playbook, each with pillar, impact, effort, and a done flag |

### Brand history

```
GET /v1/projects/{brand_id}/history
```

Completed analyses over time for one brand: Answer Share, AnswerRank Score, and questions appeared in. Use it to chart movement.

### Start an analysis

```
POST /v1/projects/{brand_id}/runs
Content-Type: application/json

{
  "topic": "project management for agencies",
  "includeBranded": false
}
```

Both fields are optional. Omit `topic` to measure the whole category. `includeBranded` defaults to `false`, because questions that name your brand almost always produce answers that mention it, which inflates every number derived from them.

Returns `202` immediately with the new analysis, before results exist:

```json
{
  "id": "run_xyz789",
  "projectId": "proj_abc123",
  "topic": "project management for agencies",
  "status": "queued",
  "createdAt": "2026-08-19T10:18:00.000Z"
}
```

**This spends one analysis credit.** Results take a few minutes. Poll `GET /v1/runs` until the status is `complete`, then read the result endpoints.

### Explore more questions

```
POST /v1/runs/{run_id}/explore
```

Appends a fresh batch of questions to a completed analysis and rescores over the full set, without re-running everything. **Spends one credit.**

---

## Credits

Reading never costs anything. Only two operations spend a credit, and both enforce the same plan gate and monthly quota as the web application:

| Operation | Cost |
|---|---|
| Every `GET` endpoint | Free |
| `POST /v1/projects/{id}/runs` | 1 credit |
| `POST /v1/runs/{id}/explore` | 1 credit |

Polling integrations are safe to run continuously. If you automate analysis starts on a schedule, remember that quota is monthly and finite.

---

## Errors

Errors return a JSON body with a message written to be shown to a person.

```json
{ "error": { "code": "unauthorized", "message": "Invalid API key" } }
```

| Status | Meaning | What to do |
|---|---|---|
| `401` | Missing, invalid, or revoked key | Prompt the user to reconnect |
| `402` | The account's plan does not include this | Show the message and link to billing |
| `404` | Brand or analysis not found for this key | Check the id |
| `409` | The brand has no completed analysis yet | Treat as empty, not as a failure. The message is safe to display |
| `429` | Too many requests | Back off and retry |

`409` matters for polling. A brand whose first analysis has not finished is a normal state, not an error.

---

## Practical notes for integrations

- **Deduplicate on `id`.** Every object has a stable id that does not change between requests.
- **Data changes only when an analysis runs.** Polling more than once an hour gains nothing.
- **Timestamps are ISO 8601 in UTC.**
- **Answer Share is a fraction.** Multiply by 100 for a percentage.
- **Bare arrays vs wrapped objects.** `/v1` list endpoints return top-level arrays. `/api/v1` endpoints wrap results in a named key.

---

## Official integrations

| Integration | Docs |
|---|---|
| WordPress | [Auto AEO plugin](https://answerrank.so/wordpress-plugin) |
| AI assistants | [MCP server](https://answerrank.so/mcp) |

---

## More documentation

- [Full documentation and AEO handbook](https://github.com/Answer-Rank/docs)
- [What is AnswerRank](https://github.com/Answer-Rank/docs/blob/main/what-is-answerrank.md)
- [answerrank.so](https://answerrank.so)

---

AnswerRank by Synthesizers.io · [Terms](https://answerrank.so/terms) · [Privacy](https://answerrank.so/policy)
