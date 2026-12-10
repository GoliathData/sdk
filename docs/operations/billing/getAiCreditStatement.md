<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# getAiCreditStatement

query · domain `billing` · requires the READ scope

The AI credit statement: `days` lists AI use per day by source over the trailing `days` (default 7, at most 31), and `tasks` lists ONE day (`taskDate`, YYYY-MM-DD, default today) per task, most first: an AI employee with one contact (`employeeName`, `contactName`, `sessionId` when you may open the contact), a chat or a scheduled task run (spend and source only, never its title); a workflow's AI steps and AI calls are one row each, not split by workflow. Top 50; the rest, and tasks under a credit, is `otherTaskCredits`. `taskDate` must be within the last 31 days. `tasks` null means that day's read failed; say so, never none. Pass `timeZone` (the person's IANA zone) so days are theirs. 1 credit = 1 cent. It is AI usage, a few uncharged previews included: the charged total is getAiCreditUsage `creditsConsumed`. `days` null means the split is incomplete right now; say so, never zero. The last day is today so far.

## Call

```ts
const result = await client.billing.getAiCreditStatement()
// → Promise<GetAiCreditStatementQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `GetAiCreditStatementQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `days` | `Int` | no | — |
| `timeZone` | `String` | no | — |
| `taskDate` | `String` | no | — |

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "subscriptionQuery": {
    "aiCreditStatement": {
      "timeZone": true,
      "windowDays": true,
      "days": {
        "date": true,
        "credits": true,
        "sources": {
          "label": true,
          "credits": true
        }
      },
      "taskDate": true,
      "tasks": {
        "label": true,
        "sessionId": true,
        "title": true,
        "employeeName": true,
        "contactId": true,
        "contactName": true,
        "credits": true
      },
      "otherTaskCredits": true
    }
  }
}
```
