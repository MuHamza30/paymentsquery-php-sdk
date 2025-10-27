
# Issuer 1

An object containing information returned by the issuer.

## Structure

`Issuer1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `authorizationCode` | `string` | Required | A code returned by the card issuer for a successful authorization. Used in reconciliation and dispute management.<br><br>**Constraints**: *Pattern*: `^[a-zA-Z0-9]+$` | getAuthorizationCode(): string | setAuthorizationCode(string authorizationCode): void |

## Example (as JSON)

```json
{
  "authorizationCode": "T31306"
}
```

