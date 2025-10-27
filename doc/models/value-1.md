
# Value 1

An object that contains the amount and currency requested for settlement.

## Structure

`Value1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | [`int`](../../doc/models/number.md) | Required | This is a whole number including the currency exponent (e.g. GBP has an exponent of 2, so for Â£2.50 supply:`250`). | getAmount(): int | setAmount(int amount): void |
| `currency` | `string` | Required | The 3 digit currency code. | getCurrency(): string | setCurrency(string currency): void |

## Example (as JSON)

```json
{
  "amount": 214,
  "currency": "currency2"
}
```

