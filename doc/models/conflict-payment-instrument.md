
# Conflict Payment Instrument

## Structure

`ConflictPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `cardNumber` | `?string` | Optional | - | getCardNumber(): ?string | setCardNumber(?string cardNumber): void |
| `cardHolderName` | `?string` | Optional | - | getCardHolderName(): ?string | setCardHolderName(?string cardHolderName): void |
| `cardExpiryDate` | [`?ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. | getCardExpiryDate(): ?ExpiryDate | setCardExpiryDate(?ExpiryDate cardExpiryDate): void |
| `billingAddress` | [`?BillingAddress`](../../doc/models/billing-address.md) | Optional | Contains the billing address information. | getBillingAddress(): ?BillingAddress | setBillingAddress(?BillingAddress billingAddress): void |

## Example (as JSON)

```json
{
  "type": "type8",
  "cardNumber": "cardNumber8",
  "cardHolderName": "cardHolderName6",
  "cardExpiryDate": {
    "year": 98,
    "month": 66
  },
  "billingAddress": {
    "address1": "address10",
    "address2": "address24",
    "address3": "address32",
    "postalCode": "postalCode6",
    "city": "city8",
    "state": "state2",
    "countryCode": "countryCode2"
  }
}
```

