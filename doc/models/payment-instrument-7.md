
# Payment Instrument 7

## Structure

`PaymentInstrument7`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type3Enum)`](../../doc/models/type-3-enum.md) | Optional | The type of instrument. | getType(): ?string | setType(?string type): void |
| `cardNumber` | `?string` | Optional | Customer's card number.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` | getCardNumber(): ?string | setCardNumber(?string cardNumber): void |
| `cardHolderName` | `?string` | Optional | The name on your customer's card. Required if  instruction.tokenCreation is present. However we recommend that you supply this to improve authentication rates.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` | getCardHolderName(): ?string | setCardHolderName(?string cardHolderName): void |
| `expiryDate` | [`?ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. | getExpiryDate(): ?ExpiryDate | setExpiryDate(?ExpiryDate expiryDate): void |
| `cvc` | `?string` | Optional | CVC is a unique set of 3 or 4 numbers on the back of the card. Our API checks to see if the CVC supplied matches the CVC held by the issuing bank.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `4`, *Pattern*: `[0-9]*$` | getCvc(): ?string | setCvc(?string cvc): void |
| `billingAddress` | [`?BillingAddress`](../../doc/models/billing-address.md) | Optional | Contains the billing address information. | getBillingAddress(): ?BillingAddress | setBillingAddress(?BillingAddress billingAddress): void |
| `routing` | [`?Routing`](../../doc/models/routing.md) | Optional | An object containing specific routing preferences. | getRouting(): ?Routing | setRouting(?Routing routing): void |
| `sessionHref` | `?string` | Optional | An http address that contains your Checkout session providing the card details. | getSessionHref(): ?string | setSessionHref(?string sessionHref): void |
| `href` | `?string` | Optional | An http address that contains your link to an Access Token. | getHref(): ?string | setHref(?string href): void |
| `cvcSessionHref` | `?string` | Optional | Href to the Checkout session providing the Card Verification Code (CVC).__Note:__ Provide a value in `cvcSessionHref` or `cvc`, never both. | getCvcSessionHref(): ?string | setCvcSessionHref(?string cvcSessionHref): void |
| `walletToken` | `?string` | Optional | - | getWalletToken(): ?string | setWalletToken(?string walletToken): void |

## Example (as JSON)

```json
{
  "cardNumber": "4000000000001091",
  "cardHolderName": "Sherlock Holmes",
  "cvc": "123",
  "cvcSessionHref": "https://try.access.worldpay.com/sessions/eyJrIjoxLCJkIjoiNjQxbUsw...",
  "type": "plain",
  "expiryDate": {
    "year": 20,
    "month": 244
  }
}
```

