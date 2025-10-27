
# Payments Card Plain Payment Instrument

## Structure

`PaymentsCardPlainPaymentInstrument`

## Inherits From

[`PaymentsPaymentInstrument`](../../doc/models/payments-payment-instrument.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cardNumber` | `string` | Required | Customer's card number.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` | getCardNumber(): string | setCardNumber(string cardNumber): void |
| `cardHolderName` | `?string` | Optional | The name on your customer's card. Required if  instruction.tokenCreation is present. However we recommend that you supply this to improve authentication rates.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getCardHolderName(): ?string | setCardHolderName(?string cardHolderName): void |
| `expiryDate` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Required | Contains your customer's card or token expiry date. | getExpiryDate(): ExpiryDate | setExpiryDate(ExpiryDate expiryDate): void |
| `cvc` | `?string` | Optional | CVC is a unique set of 3 or 4 numbers on the back of the card. Our API checks to see if the CVC supplied matches the CVC held by the issuing bank.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `4`, *Pattern*: `[0-9]*$` | getCvc(): ?string | setCvc(?string cvc): void |
| `billingAddress` | [`?BillingAddress`](../../doc/models/billing-address.md) | Optional | Contains the billing address information. | getBillingAddress(): ?BillingAddress | setBillingAddress(?BillingAddress billingAddress): void |
| `routing` | [`?Routing`](../../doc/models/routing.md) | Optional | An object containing specific routing preferences. | getRouting(): ?Routing | setRouting(?Routing routing): void |

## Example (as JSON)

```json
{
  "cardNumber": "4000000000001091",
  "cardHolderName": "Sherlock Holmes",
  "expiryDate": {
    "year": 2028,
    "month": 6
  },
  "cvc": "123",
  "type": "plain",
  "billingAddress": {
    "address1": "address10",
    "address2": "address24",
    "address3": "address32",
    "postalCode": "postalCode6",
    "city": "city8",
    "state": "state2",
    "countryCode": "countryCode2"
  },
  "routing": {
    "preferredCardBrand": "amex"
  }
}
```

