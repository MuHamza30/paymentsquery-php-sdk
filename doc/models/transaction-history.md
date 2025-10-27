
# Transaction History

Object containing details of the last transaction.

## Structure

`TransactionHistory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `attemptsLastDay` | [`?int`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last 24 hours. | getAttemptsLastDay(): ?int | setAttemptsLastDay(?int attemptsLastDay): void |
| `attemptsLastYear` | [`?int`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last year. | getAttemptsLastYear(): ?int | setAttemptsLastYear(?int attemptsLastYear): void |
| `completedLastSixMonths` | [`?int`](../../doc/models/number.md) | Optional | Number of purchases with this customer account during the previous six months. | getCompletedLastSixMonths(): ?int | setCompletedLastSixMonths(?int completedLastSixMonths): void |
| `addCardsLastDay` | [`?int`](../../doc/models/number.md) | Optional | Number of attempts to add a card in the last 24hrs. | getAddCardsLastDay(): ?int | setAddCardsLastDay(?int addCardsLastDay): void |
| `shippingAddressFirstUsedAt` | `?string` | Optional | When the shipping address used for the transaction was first used. | getShippingAddressFirstUsedAt(): ?string | setShippingAddressFirstUsedAt(?string shippingAddressFirstUsedAt): void |

## Example (as JSON)

```json
{
  "attemptsLastDay": 178,
  "attemptsLastYear": 180,
  "completedLastSixMonths": 56,
  "addCardsLastDay": 96,
  "shippingAddressFirstUsedAt": "shippingAddressFirstUsedAt4"
}
```

