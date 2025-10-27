
# Payments Partial Refund Request

## Structure

`PaymentsPartialRefundRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reference` | `string` | Required | - | getReference(): string | setReference(string reference): void |
| `value` | [`Value`](../../doc/models/value.md) | Required | - | getValue(): Value | setValue(Value value): void |

## Example (as JSON)

```json
{
  "reference": "reference8",
  "value": {
    "currency": "USD",
    "amount": 250
  }
}
```

