<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# listPipelineItemActivity

query · domain `pipelineItems` · requires the READ scope

One pipeline item's activity feed, most-recent-first — the audit trail behind "who changed the price on this pipeline item, and when did it get reassigned?". Each event carries eventType, createdAt, actor (the person, null for system/automation), and a SuperJSON `payload` whose `json` object holds the per-eventType detail. Pass `eventTypes` to narrow to the types you care about — a narrowed read pages at the DATABASE, so a sparse type's full history stays reachable however busy the rest of the feed is; omit it for the mixed feed, which caps at the 200 most recent events. Page with `offset`. THE FULL eventType VOCABULARY, with the payload keys under `payload.json` for each (there is no schema expansion for a SuperJSON scalar, so this text is the only description of the shape). Money keys are cents, `*Bps` are basis points, dates are ISO 8601, and a `from*` key is null when the field had no previous value: `STAGE_CHANGED` (fromStageId, fromStageName, toStageId, toStageName — names are snapshotted at write time, so a renamed stage keeps them; workflow: {workflowAutomationId, name} of the workflow VERSION that made the move (not its workflowGroupId; a republish gives a new one), else absent or null; byPerson: true if a person moved it in-app); `VALUE_CHANGED` (fromCents, toCents — the pipeline item price; fromSellerText: {textMessageId, quote, saidAt} when an AI List set the value from the seller's own text — the text, their words and when they sent it — else absent); `COMMISSION_CHANGED` and `TEAM_SPLIT_CHANGED` (fromCents, toCents, fromBps, toBps — the pair that answers commission-history questions); `CLOSE_DATE_CHANGED` (fromDate, toDate); `DESCRIPTION_CHANGED` (no keys beyond actor: the text is the pinned note; only a person's own in-app edit writes one); `WORKFLOW_UPDATED` (workflow: {workflowAutomationId, name} of the workflow whose "Update the deal" step changed the item; changes: [{label, to}], each thing it set in order, e.g. {label: "Close date", to: "2026-12-09"}; written instead of VALUE_CHANGED / CLOSE_DATE_CHANGED for those writes); `ASSIGNED` and `UNASSIGNED` (userId, userName — the person the pipeline item was assigned to or taken from, NOT the actor who did it); `CONTACT_LINKED` and `CONTACT_UNLINKED` (contactId, contactName); `TASK_ADDED` and `TASK_COMPLETED` (taskId, taskTitle, isAppointment — true means it was an appointment, not a to-do; workflow: on TASK_COMPLETED, the workflow whose step completed it, else absent; agent: on TASK_ADDED, {agentId, name} of the AI employee that added the task, whose actor is then null, else absent); `TASK_CHANGED` (a workflow's Change a task step: taskId, taskTitle, changes — REASSIGNED, DUE_DATE_MOVED, NOTE_ADDED; assigneeNames, dueAt; workflow: {workflowAutomationId, name}); `FILE_ADDED` and `FILE_REMOVED` (fileId, fileName); `DEAL_CREATED`, `DEAL_ARCHIVED`, `DEAL_RESTORED` (no payload keys beyond actor); `COMMENT` (body — the comment text; listPipelineItemComments is the same feed pre-narrowed to this type); `SCRAPER_HEALTH_MOVED` (only on Scraper Health cards — the reasoning written with each move by moveScraperHealthCard / upsertScraperHealthCard: healthActor (monitor | doctor | person — which kind of mover, since `actor` is always the key owner), fromStage and toStage (stage NAMES, fromStage null on the event that opened the card), why, checked, found, nextTime (free text, null when not given), delivered, expected, windowDays (the numbers at that moment), handoffSummary (the short "what happened, where it stands" a person reads first)); `CONTRACT_EVENT` (contractId, envelopeId: the contract and its signing attempt; kind: SENT, OPENED, SIGNED, COMPLETED, DECLINED, VOIDED or EXPIRED; recipientId: the signer who opened, signed or declined, null otherwise; fileId: on COMPLETED, the signed PDF filed on the contract contacts. The title and names are not in the payload: read the contract for them). Those twenty-two are the whole vocabulary: an eventType outside this list does not exist. What the feed does NOT record is edits to a pipeline item's title or custom-field values — no event type covers them, so their history is not reconstructable here, except those a workflow's Update the deal step made, which its WORKFLOW_UPDATED row lists — nor a description edit made through this API, an AI employee or an agent tool (DESCRIPTION_CHANGED covers only a person's own in-app edits), so no DESCRIPTION_CHANGED event does not mean the description was never changed.

## Call

```ts
const result = await client.pipelineItems.listPipelineItemActivity({ pipelineItemId: '<id>' })
// → Promise<ListPipelineItemActivityQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `ListPipelineItemActivityQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `pipelineItemId` | `ID!` | yes | — |
| `limit` | `Int` | no | 50 |
| `offset` | `Int` | no | — |
| `eventTypes` | `[PipelineItemActivityEventType!]` | no | — |

## Gateway notes

- The `limit` variable is clamped server-side to a maximum of 50.
- Org-guarded: the gateway verifies the ids you pass belong to your organization before executing (403 otherwise).

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "pipelineItemQuery": {
    "getPipelineItem": {
      "id": true,
      "events": {
        "id": true,
        "eventType": true,
        "createdAt": true,
        "actor": {
          "userId": true,
          "name": true
        },
        "payload": true,
        "taskNow": true
      }
    }
  }
}
```
