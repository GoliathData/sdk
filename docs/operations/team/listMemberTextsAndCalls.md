<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# listMemberTextsAndCalls

query · domain `team` · requires the READ scope

THE TEXTS AND CALLS ONE PERSON MADE in a time window, one row each — "list every call and text Sam sent today, with contact and time" — in ONE call: textItems (sentAt, status, contactPhoneNumber, textConversationId) and callItems (startedAt, direction, status, durationSeconds, contactPhoneNumber), newest first. They are the rows getMemberActivity counts (texts.attempted texts; outboundCalls + inboundCalls calls), read by the same rules, so they agree but for a text still sending as it is read. At most 500 of each: when texts.attempted (or the call count) is larger, the list holds the newest, so split the window for the rest. Only work the person did themselves: AI-employee and workflow texts and AI-bridged calls are never theirs. A contact is named by phone number: find the contact with a phone search when the person wants the name. WINDOW and WHO: as getMemberActivity (ISO times with an offset in the user's zone, at most 93 days; omit userId for the key owner; a teammate needs VIEW_ALL_PHONES).

## Call

```ts
const result = await client.team.listMemberTextsAndCalls({ startDate: <DateTime>, endDate: <DateTime> })
// → Promise<ListMemberTextsAndCallsQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `ListMemberTextsAndCallsQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `startDate` | `DateTime!` | yes | — |
| `endDate` | `DateTime!` | yes | — |
| `userId` | `ID` | no | — |

## Gateway notes

- Org-guarded: the gateway verifies the ids you pass belong to your organization before executing (403 otherwise).

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "teamAnalyticsQuery": {
    "memberActivity": {
      "startDate": true,
      "endDate": true,
      "firstDay": true,
      "lastDay": true,
      "days": true,
      "timeZone": true,
      "userId": true,
      "name": true,
      "texts": {
        "attempted": true
      },
      "calls": {
        "outboundCalls": true,
        "inboundCalls": true
      },
      "textItems": {
        "id": true,
        "sentAt": true,
        "status": true,
        "contactPhoneNumber": true,
        "textConversationId": true
      },
      "callItems": {
        "id": true,
        "startedAt": true,
        "direction": true,
        "status": true,
        "durationSeconds": true,
        "contactPhoneNumber": true
      }
    }
  }
}
```
