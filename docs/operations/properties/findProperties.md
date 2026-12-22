<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# findProperties

query · domain `properties` · requires the READ scope

Search properties by (partial) address. Returns address suggestions with the property id (esId) to use in getProperty. `suggested: true` marks a guess offered because nothing matched the address (such as a neighbouring house or another street type): confirm it before using it. On any match, compare the city, ZIP and unit.

## Call

```ts
const result = await client.properties.findProperties({ addressString: '<text>' })
// → Promise<FindPropertiesQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `FindPropertiesQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `addressString` | `String!` | yes | — |
| `limit` | `Int` | no | 10 |
| `offset` | `Int` | no | 0 |

## Gateway notes

- The `limit` variable is clamped server-side to a maximum of 50.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "property": {
    "autocompleteProperties": {
      "results": {
        "esId": true,
        "fullAddress": true,
        "line1": true,
        "line2": true,
        "city": true,
        "state": true,
        "zipCode": true,
        "parcelId": true,
        "mlsStatus": true,
        "suggested": true
      },
      "totalCount": true,
      "hasMore": true
    }
  }
}
```
