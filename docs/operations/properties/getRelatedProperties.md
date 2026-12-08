<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# getRelatedProperties

query · domain `properties` · requires the READ scope

Batch property attributes by id (esId): owner of record and mailing address, beds/baths/size, year built, last sale, value, occupancy, county, lat/long, years owned, `ownerPortfolioSize` (parcels the owner holds), `estimatedEquity` ({ dollars, percent }: the equity the property page shows, against the open loans on the current ownership, negative when underwater; the open loan balance is value minus equity dollars; unrounded estimates, so round to whole dollars and percent; null when no honest figure exists). Spends one export credit per returned property not yet paid for (see getProperty).

## Call

```ts
const result = await client.properties.getRelatedProperties({ propertyIds: ['<id>'] })
// → Promise<GetRelatedPropertiesQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `GetRelatedPropertiesQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `propertyIds` | `[ID!]!` | yes | — |

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "property": {
    "fetchRelatedProperties": {
      "propertyId": true,
      "propertyType": true,
      "numberOfBedrooms": true,
      "numberOfBathrooms": true,
      "livingAreaSquareFeet": true,
      "yearBuilt": true,
      "lastSaleDate": true,
      "lastSaleAmount": true,
      "estimatedValueDollars": true,
      "ownerOccupied": true,
      "mlsStatus": true,
      "spicyLeadScore": true,
      "nameOnDeedUnformatted": true,
      "coOwnerNameOnDeedUnformatted": true,
      "ownerAddressFull": true,
      "addressFull": true,
      "countyFips": true,
      "countyName": true,
      "latitude": true,
      "longitude": true,
      "yearsOfOwnership": true,
      "ownerPortfolioSize": true,
      "estimatedEquity": {
        "dollars": true,
        "percent": true
      }
    }
  }
}
```
