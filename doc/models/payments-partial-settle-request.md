
# Payments Partial Settle Request

## Structure

`PaymentsPartialSettleRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reference` | `string` | Required | - | getReference(): string | setReference(string reference): void |
| `sequence` | [`?PaymentsSequence`](../../doc/models/payments-sequence.md) | Optional | The sequence number and total number of expected partial settlement requests for the payment. | getSequence(): ?PaymentsSequence | setSequence(?PaymentsSequence sequence): void |
| `value` | [`Value`](../../doc/models/value.md) | Required | - | getValue(): Value | setValue(Value value): void |

## Example (as JSON)

```json
{
  "reference": "reference2",
  "value": {
    "currency": "USD",
    "amount": 250
  },
  "sequence": {
    "number": 170,
    "total": 22
  }
}
```

