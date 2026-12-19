<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# regenerateWorkflowWebhookUrl

mutation · domain `workflows` · requires the WRITE scope

Give an EVENT workflow (one started by its webhook) a new webhook URL, by group id, and return it. The old URL is refused from this call on and cannot be brought back, so whatever posts to it (a form, Zapier, a lead vendor) stops starting the workflow until it is pointed at the new one. The workflow, its versions, runs and lead source are unchanged. Org admins only; refused for a workflow that is not EVENT or is deleted. Confirm with the user first, and give them the new URL.

## Call

```ts
const result = await client.workflows.regenerateWorkflowWebhookUrl({ workflowGroupId: '<id>' }, { idempotencyKey: crypto.randomUUID() })
// → Promise<RegenerateWorkflowWebhookUrlMutation>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `RegenerateWorkflowWebhookUrlMutation` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `workflowGroupId` | `ID!` | yes | — |

## Gateway notes

- Idempotent: pass `options.idempotencyKey` (e.g. a UUID) so retries can never double-fire the side effect.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "workflowAutomationsMutation": {
    "regenerateEventWorkflowWebhookUrl": true
  }
}
```
