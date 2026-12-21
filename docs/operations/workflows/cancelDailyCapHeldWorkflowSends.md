<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# cancelDailyCapHeldWorkflowSends

mutation · domain `workflows` · requires the WRITE scope

Cancel the texts of chosen workflow versions (workflowAutomationId, at most 20) that a spent daily texting limit is holding, at most 100 a call. Each is recorded as skipped in its run's history and the run moves on to its next step; runs stay enrolled and workflows are unchanged. Texts waiting on sending hours or credits are left alone. Only texts queued by queuedBefore (default: now) are taken, so the next step's texts of those runs are not: while moreHeld is true, call again passing the returned queuedBefore. notCancelledCount counts texts that started sending meanwhile.

## Call

```ts
const result = await client.workflows.cancelDailyCapHeldWorkflowSends({ workflowAutomationIds: ['<id>'] }, { idempotencyKey: crypto.randomUUID() })
// → Promise<CancelDailyCapHeldWorkflowSendsMutation>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `CancelDailyCapHeldWorkflowSendsMutation` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `workflowAutomationIds` | `[ID!]!` | yes | — |
| `queuedBefore` | `DateTime` | no | — |

## Gateway notes

- Idempotent: pass `options.idempotencyKey` (e.g. a UUID) so retries can never double-fire the side effect.
- Org-guarded: the gateway verifies the ids you pass belong to your organization before executing (403 otherwise).

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "workflowAutomationsMutation": {
    "cancelDailyCapHeldWorkflowSends": {
      "cancelledCount": true,
      "notCancelledCount": true,
      "moreHeld": true,
      "queuedBefore": true
    }
  }
}
```
