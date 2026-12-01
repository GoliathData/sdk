<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# getTeamMemberActivityTimeseries

query · domain `team` · requires the ADMIN scope

Daily PER-TEAMMATE activity for a reporting period (same period values as getTeamAnalyticsOverview): one row per teammate per day with calls (missed included), completedCalls (connected), missedCalls, conversationCalls, texts, emails, logins, sessions and sessionMinutes (time logged in to the app). Every teammate gets a row for each day, zeros included, so YEAR_TO_DATE returns teammates × days rows: ask for the shortest period that answers. The answer to "time logged in per agent" and a daily per-agent report. Nightly (asOfDate), never today; for today use getTeamCallStats and countOutboundTexts. Admins.

## Call

```ts
const result = await client.team.getTeamMemberActivityTimeseries()
// → Promise<GetTeamMemberActivityTimeseriesQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `GetTeamMemberActivityTimeseriesQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `period` | `AgentAnalyticsPeriod` | no | THIRTY_DAYS |

## Gateway notes

- The organization is derived from your API key — do not send an `orgId` variable (any value sent is ignored).
- Rate limited: shares the per-key analytics bucket; 429s carry a Retry-After header.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "teamAnalyticsQuery": {
    "agentUserActivityTimeseries": {
      "asOfDate": true,
      "rows": {
        "asOfDate": true,
        "userId": true,
        "userName": true,
        "userEmail": true,
        "calls": true,
        "completedCalls": true,
        "missedCalls": true,
        "conversationCalls": true,
        "texts": true,
        "emails": true,
        "logins": true,
        "sessions": true,
        "sessionMinutes": true
      }
    }
  }
}
```
