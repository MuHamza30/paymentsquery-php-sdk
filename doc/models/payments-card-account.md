
# Payments Card Account

## Structure

`PaymentsCardAccount`

## Inherits From

[`PaymentsRecipientAccount`](../../doc/models/payments-recipient-account.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cardNumber` | `string` | Required | Recipient's card number.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` | getCardNumber(): string | setCardNumber(string cardNumber): void |

## Example (as JSON)

```json
{
  "type": "card",
  "cardNumber": "cardNumber4"
}
```

