
# Payments Sequence

The sequence number and total number of expected partial settlement requests for the payment.

## Structure

`PaymentsSequence`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `number` | [`int`](../../doc/models/number.md) | Required | - | getNumber(): int | setNumber(int number): void |
| `total` | [`int`](../../doc/models/number.md) | Required | - | getTotal(): int | setTotal(int total): void |

## Example (as JSON)

```json
{
  "number": 212,
  "total": 104
}
```

