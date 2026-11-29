<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# getTextingRegistrationStatus

query · domain `communications` · requires the READ scope

The organization's A2P 10DLC BULK campaign lanes, STATUS ONLY: each brand holding them (`status`, `statusLabel`, `useCaseLabel`) and those lanes (`sendReady` true = approved and able to text; `rejectionReasons` when a carrier refused it). The everyday lines' registration is never listed here, so an approved brand with no sendingCampaigns is not 'no campaign': whether the org is registered and can text is textingReadiness (on getSendingLimits and listCommunicationChannels). Read-only: file or refile the everyday registration with getTextingRegistrationForm then fileTextingRegistration (admins); a bulk lane's resubmit is in the Goliath app (Settings → Phone → Registration).

## Call

```ts
const result = await client.communications.getTextingRegistrationStatus()
// → Promise<GetTextingRegistrationStatusQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `GetTextingRegistrationStatusQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

None — call the method with no variables argument.

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "twilioQuery": {
    "a2pRegistrations": {
      "id": true,
      "brandName": true,
      "useCaseLabel": true,
      "status": true,
      "statusLabel": true,
      "sendingCampaigns": {
        "id": true,
        "status": true,
        "statusLabel": true,
        "sendReady": true,
        "rejectionReasons": true
      }
    }
  }
}
```
