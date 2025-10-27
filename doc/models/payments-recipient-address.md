
# Payments Recipient Address

## Structure

`PaymentsRecipientAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `postalCode` | `?string` | Optional | The postal code of the recipient. Relevant only in the UK.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10`, *Pattern*: `^[A-Za-z0-9 ]*$` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |

## Example (as JSON)

```json
{
  "postalCode": "postalCode2"
}
```

