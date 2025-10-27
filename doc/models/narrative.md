
# Narrative

The text that appears on your customer's statement. Used to identify the merchant.

## Structure

`Narrative`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `line1` | `string` | Required | line1 is used to provide basic details about the merchant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24`, *Pattern*: `^[a-zA-Z0-9 ,./-]*$` | getLine1(): string | setLine1(string line1): void |
| `line2` | `?string` | Optional | line2 is used for additional context about the payment or merchant. E.g. Order number or Merchant phone number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `24`, *Pattern*: `^[a-zA-Z0-9 ,./-]*$` | getLine2(): ?string | setLine2(?string line2): void |

## Example (as JSON)

```json
{
  "line1": "line12",
  "line2": "line24"
}
```

