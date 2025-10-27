
# Narrative 1

The text that appears on your customer's statement. Used to identify the merchant.

## Structure

`Narrative1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `line1` | `string` | Required | The first line of the narrative which appears on your customer's statement (24 characters max. If character is not supported it is replaced with a space). | getLine1(): string | setLine1(string line1): void |
| `line2` | `?string` | Optional | Additional details about the payment e.g. order number, telephone number. | getLine2(): ?string | setLine2(?string line2): void |

## Example (as JSON)

```json
{
  "line1": "line12",
  "line2": "line24"
}
```

