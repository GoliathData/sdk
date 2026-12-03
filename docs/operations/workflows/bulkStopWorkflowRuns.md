<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# bulkStopWorkflowRuns

mutation · domain `workflows` · requires the WRITE scope

Permanently stop many runs at once by explicit id (cap 500): PENDING, RUNNING or PAUSED (terminal: a stopped run cannot be resumed), cancelling their queued sends. Ids that already finished or are not visible to you are counted in skippedCount, not errored; so are campaign-owned runs and runs being moved between workflow engines, which may still be unfinished.

## Call

```ts
const result = await client.workflows.bulkStopWorkflowRuns({ workflowAutomationRunIds: ['<id>'] }, { idempotencyKey: crypto.randomUUID() })
// → Promise<BulkStopWorkflowRunsMutation>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `BulkStopWorkflowRunsMutation` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `workflowAutomationRunIds` | `[ID!]!` | yes | — |

## Gateway notes

- Idempotent: pass `options.idempotencyKey` (e.g. a UUID) so retries can never double-fire the side effect.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "workflowAutomationsMutation": {
    "bulkStopWorkflowRuns": {
      "transitionedCount": true,
      "skippedCount": true
    }
  }
}
```
