<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# addSuggestedHomeWidget

mutation · domain `notifications` · requires the WRITE scope

Put one of Goliath's ready-made widgets (Home's Add widget › Suggested for you, by `key`, e.g. leadsByCounty: new leads this week in the team's counties) on your own Home: it is made a page in your Pages, then placed first after Catch up, or with `replaceTileId` in place of that idea tile (kind idea), which goes. `size`: small, wide, large or full; `style`: plain, sky, sage, dusk or sand. Refused for a key not offered to you and on a full Home. Returns Home after it.

## Call

```ts
const result = await client.notifications.addSuggestedHomeWidget({ key: '<text>', size: '<text>' }, { idempotencyKey: crypto.randomUUID() })
// → Promise<AddSuggestedHomeWidgetMutation>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `AddSuggestedHomeWidgetMutation` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `key` | `String!` | yes | — |
| `size` | `String!` | yes | — |
| `style` | `String` | no | — |
| `replaceTileId` | `String` | no | — |

## Gateway notes

- Idempotent: pass `options.idempotencyKey` (e.g. a UUID) so retries can never double-fire the side effect.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "todayMutation": {
    "addSuggestedHomeWidget": {
      "source": true,
      "summaries": {
        "tileId": true,
        "kind": true,
        "pageId": true,
        "size": true,
        "style": true,
        "draft": true
      }
    }
  }
}
```
