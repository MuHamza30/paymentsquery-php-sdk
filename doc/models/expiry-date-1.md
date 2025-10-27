
# Expiry Date 1

The expiry date of the card or network token (where the supplied paymentInstrument was `card/wallet+applepay`, `card/wallet+googlepay`, `card/networkToken`, `card/networkToken+applepay` or `card/networkToken+googlepay`).

## Structure

`ExpiryDate1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `month` | [`?int`](../../doc/models/number.md) | Optional | - | getMonth(): ?int | setMonth(?int month): void |
| `year` | [`?int`](../../doc/models/number.md) | Optional | - | getYear(): ?int | setYear(?int year): void |

## Example (as JSON)

```json
{
  "month": 238,
  "year": 14
}
```

