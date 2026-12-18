<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# findPipelineItems

query · domain `pipelineItems` · requires the READ scope

Search AND TOTAL the pipeline items you can see: `totals` sums EVERY match, not the page (price, average, commission; totalCount is the count), so a total is one call. Filters: title, contact (contactIds: pipeline items of ANY of these contacts in ONE read, matched by each row's linked contacts; page hasMore before calling one dealless, never a findPipelineItems per contact), pipeline, stage (stageId, or stageName in all your own pipelines), outcome OPEN/WON/LOST, stageChangedAfter/Before (last stage move, eg a win; Before exclusive), closeDateAfter/Before, archived, assignees. Page with offset. afterId is for scripts copying a whole board: ids in order from 00000000-0000-0000-0000-000000000000, and it skips rows if started after an offset page. TEXT — textContains finds a pipeline item whose title, description, live comments or LINK field values hold EVERY one of its words (at most 8, each with 3 letters or digits in a row, a "quoted phrase" one word; one matching too much to finish in 10 s is INVALID_INPUT; each literal, % and _ plain, any field; textIn narrows: TITLE, DESCRIPTION, COMMENTS, LINKS); each row it kept is in textMatches with the fields that held a word. linkUrl finds the item carrying exactly that link (a Slack permalink) in a LINK field. NUMBERS — quote `totals` as they read; never add, average or count rows yourself. IMPORTANT: archived pipeline items are INCLUDED BY DEFAULT (they sort last). Pass isArchived: false for active-only, always for "what is in my pipeline", or true to find archived ones (to restore with archivePipelineItem); check each result's isArchived before calling a pipeline item current. Each pipeline item carries its assigned users — an empty array means the pipeline item is UNASSIGNED, nobody owns it — and its linked contacts (id + name). hasAssignedUsers: false gives the unowned pipeline items over every pipeline item you can see (totalCount is the count); userIds (listTeammates, never empty) gives one person's. Whether anyone is on a linked CONTACT comes only from getContact, one call per contact; a partner org's contact it refuses is "not visible to you", not "nobody". Each row carries the commission figures: commissionCents (the derived GCI) and the stored commissionAmountCents / commissionPercentBps / teamSplitAmountCents / teamSplitPercentBps, so a portfolio money question ("our GCI on everything closing this month") is one page. Read them as getPipelineItem documents: amount XOR percent per side; all-null means no commission RECORDED, not zero. participantSplits is NOT here (getPipelineItem). `customFieldValues` IS here, LEANER than on getPipelineItem: the value plus the field NAME (`pipelineItemCustomField { name }`), no ids or type, for surveying (who holds which card, which have no Difficulty set) rather than writing back. Read the ONE sub-field matching the type, as getPipelineItem documents. A field never given a value is absent, so an empty list means nothing filled in, never no fields. Custom fields multiply per row: on a `truncated` page lower `limit` rather than assume the missing pipeline items have no values. TASKS — `taskSummary` counts open tasks and appointments on the DEAL (not its contacts); 0 means none, so "which pipeline items have no task" is this page. In Ask Goliath omitting isArchived reads live pipeline items only; null reads both.

## Call

```ts
const result = await client.pipelineItems.findPipelineItems()
// → Promise<FindPipelineItemsQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `FindPipelineItemsQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `titleContains` | `String` | no | — |
| `textContains` | `String` | no | — |
| `textIn` | `[PipelineItemTextField!]` | no | — |
| `linkUrl` | `String` | no | — |
| `contactId` | `ID` | no | — |
| `contactIds` | `[ID!]` | no | — |
| `pipelineId` | `ID` | no | — |
| `stageId` | `ID` | no | — |
| `isArchived` | `Boolean` | no | — |
| `hasAssignedUsers` | `Boolean` | no | — |
| `userIds` | `[ID!]` | no | — |
| `stageName` | `String` | no | — |
| `outcome` | `PipelineItemOutcomeFilter` | no | — |
| `stageChangedAfter` | `DateTime` | no | — |
| `stageChangedBefore` | `DateTime` | no | — |
| `closeDateAfter` | `DateTime` | no | — |
| `closeDateBefore` | `DateTime` | no | — |
| `limit` | `Int` | no | 20 |
| `offset` | `Int` | no | 0 |
| `afterId` | `ID` | no | — |

## Gateway notes

- The `limit` variable is clamped server-side to a maximum of 50.
- Org-guarded: the gateway verifies the ids you pass belong to your organization before executing (403 otherwise).

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "pipelineItemQuery": {
    "findPipelineItems": {
      "textMatches": {
        "pipelineItemId": true,
        "fields": true
      },
      "pipelineItems": {
        "id": true,
        "title": true,
        "priceCents": true,
        "priceFormatted": true,
        "closeDate": true,
        "isArchived": true,
        "createdAt": true,
        "updatedAt": true,
        "lastStageChangeAt": true,
        "commissionCents": true,
        "commissionAmountCents": true,
        "commissionPercentBps": true,
        "teamSplitAmountCents": true,
        "teamSplitPercentBps": true,
        "stage": {
          "id": true,
          "name": true,
          "outcome": true
        },
        "pipeline": {
          "id": true,
          "name": true
        },
        "users": {
          "id": true,
          "firstName": true,
          "lastName": true
        },
        "contacts": {
          "id": true,
          "name": true
        },
        "taskSummary": {
          "openTaskCount": true,
          "openAppointmentCount": true
        },
        "customFieldValues": {
          "textValue": true,
          "dateValue": true,
          "numberValue": true,
          "dropdownSelectedValues": true,
          "pipelineItemCustomField": {
            "name": true
          }
        }
      },
      "totalCount": true,
      "hasMore": true,
      "totals": {
        "pricedPipelineItemCount": true,
        "priceFormatted": true,
        "averagePriceFormatted": true,
        "commissionPipelineItemCount": true,
        "commissionFormatted": true
      }
    }
  }
}
```
