
# Payments Gift Cards Purchase

If the order is being used to purchase a gift card.

## Structure

`PaymentsGiftCardsPurchase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `totalValue` | [`?Value`](../../doc/models/value.md) | Optional | - | getTotalValue(): ?Value | setTotalValue(?Value totalValue): void |
| `quantity` | [`?int`](../../doc/models/number.md) | Optional | The number of gift cards being purchased. | getQuantity(): ?int | setQuantity(?int quantity): void |

## Example (as JSON)

```json
{
  "totalValue": {
    "currency": "currency6",
    "amount": 46
  },
  "quantity": 48
}
```

