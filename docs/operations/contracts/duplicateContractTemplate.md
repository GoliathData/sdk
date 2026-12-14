<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# duplicateContractTemplate

mutation · domain `contracts` · requires the WRITE scope

Copy a template as a new unpublished draft named "<name> (copy)": its signer roles, fields and values as its draft holds them, and its own copy of the PDF; the original is not changed. The person changes and publishes the copy in the app (`/contracts/templates/<id>`); a signer beyond the contact and the sender cannot be added there. Needs the manage contracts capability.

## Call

```ts
const result = await client.contracts.duplicateContractTemplate({ input: <AdminContractArchiveTemplateInput> }, { idempotencyKey: crypto.randomUUID() })
// → Promise<DuplicateContractTemplateMutation>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `DuplicateContractTemplateMutation` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `input` | `AdminContractArchiveTemplateInput!` | yes | — |

## Gateway notes

- Idempotent: pass `options.idempotencyKey` (e.g. a UUID) so retries can never double-fire the side effect.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "contractsMutation": {
    "duplicateTemplate": {
      "id": true,
      "name": true,
      "status": true
    }
  }
}
```
