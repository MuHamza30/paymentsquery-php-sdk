
# Authentication

Object that contains authentication related information.

## Structure

`Authentication`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `version` | `?string` | Optional | The version of 3DS used to process the transaction.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | getVersion(): ?string | setVersion(?string version): void |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `authenticationValue` | `?string` | Optional | - | getAuthenticationValue(): ?string | setAuthenticationValue(?string authenticationValue): void |
| `eci` | `?string` | Optional | Electronic Commerce Indicator (ECI). Indicates the outcome of the 3DS authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2` | getEci(): ?string | setEci(?string eci): void |
| `transactionId` | `?string` | Optional | A transaction identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` | getTransactionId(): ?string | setTransactionId(?string transactionId): void |
| `cryptogramAlgorithm` | [`?int`](../../doc/models/number.md) | Optional | - | getCryptogramAlgorithm(): ?int | setCryptogramAlgorithm(?int cryptogramAlgorithm): void |
| `challengePreference` | `?string` | Optional | - | getChallengePreference(): ?string | setChallengePreference(?string challengePreference): void |
| `authenticationFlow` | `?string` | Optional | - | getAuthenticationFlow(): ?string | setAuthenticationFlow(?string authenticationFlow): void |
| `networkScore` | `?string` | Optional | - | getNetworkScore(): ?string | setNetworkScore(?string networkScore): void |
| `brand` | `?string` | Optional | - | getBrand(): ?string | setBrand(?string brand): void |

## Example (as JSON)

```json
{
  "version": "2.2.0",
  "type": "type2",
  "authenticationValue": "authenticationValue0",
  "eci": "eci8",
  "transactionId": "transactionId8"
}
```

