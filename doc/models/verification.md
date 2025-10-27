
# Verification

Details of the outcome of the 3DS authentication

## Structure

`Verification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(Outcome7Enum)`](../../doc/models/outcome-7-enum.md) | Optional | If the request was authenticated successfully or an authentication outage exemption was applied in authorization. See details on [Authentication Outage](/products/payments/enable-features/3ds-authentication#how-to-enable-authentication-outage-exemptions)<br><br>**Default**: `Outcome7Enum::AUTHENTICATED` | getOutcome(): ?string | setOutcome(?string outcome): void |
| `issuerResponse` | [`?string(IssuerResponseEnum)`](../../doc/models/issuer-response-enum.md) | Optional | If the issuer decides to challenge the customer or proceed (frictionless) | getIssuerResponse(): ?string | setIssuerResponse(?string issuerResponse): void |
| `version` | `?string` | Optional | The version of 3DS used to process the transaction.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | getVersion(): ?string | setVersion(?string version): void |
| `eci` | `?string` | Optional | Electronic Commerce Indicator (ECI). Indicates the outcome of the 3DS authentication.<br><br>\| ECI \| Meaning \|<br>\| --- \| --- \|<br>\| 02 or 05 \| Fully Authenticated Transaction<br>\| 01 or 06 \| Attempted Authentication Transaction<br>\| 00 or 07 \| Non 3-D Secure Transaction<br><br>\| Scheme \| Value \|<br>\| --- \| --- \|<br>\| Mastercard \| 02, 01, 00 \|<br>\| Visa \| 05, 06, 07 \|<br>\| Amex \| 05, 06, 07 \|<br>\| JCB \| 05, 06, 07 \|<br>\| Diners \| 05, 06, 07 \|<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2` | getEci(): ?string | setEci(?string eci): void |
| `acsTransactionId` | `?string` | Optional | An identifier assigned by the Access Control Server (ACS) to identify a single transaction. Used primarily for Mastercard 3RI subsequent transactions to link the subsequent transaction back to a previous cardholder authentication. Can be disregarded unless otherwise needed.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `36` | getAcsTransactionId(): ?string | setAcsTransactionId(?string acsTransactionId): void |
| `dsTransactionId` | `?string` | Optional | Directory server transaction Id, if provided should be used in the payment authorization authentication object.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | getDsTransactionId(): ?string | setDsTransactionId(?string dsTransactionId): void |
| `status` | `?string` | Optional | Indicates the outcome of the authentication or verification request.<br><br>- `Y` - Successful authentication<br>- `N` - Failed authentication<br>- `U` - Unable to complete authentication<br>- `A` - Successful attempts authentication<br>- `C` - Challenged authentication<br>- `R` - Authentication rejected (merchant _must not_ submit for authorization)<br>- `I` - Exemption acknowledged<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2` | getStatus(): ?string | setStatus(?string status): void |
| `challengePreference` | `?string` | Optional | Indicates the preferred challenge behavior. __Returned for Cartes Bancaires authentications only__ and must be applied in the following authorization request.<br><br>- `noPreference`<br>- `noChallengeRequested`<br>- `challengeRequested`<br>- `challengeMandated`<br>- `noChallengeRequestedTRAPerformed`<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | getChallengePreference(): ?string | setChallengePreference(?string challengePreference): void |

## Example (as JSON)

```json
{
  "outcome": "authenticated",
  "issuerResponse": "frictionless",
  "version": "version6",
  "eci": "eci0",
  "acsTransactionId": "acsTransactionId4"
}
```

