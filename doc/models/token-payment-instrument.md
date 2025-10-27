
# Token Payment Instrument

## Structure

`TokenPaymentInstrument`

## Inherits From

[`PaymentsPaymentInstrument`](../../doc/models/payments-payment-instrument.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `href` | `string` | Required | An http address that contains your link to an Access Token. | getHref(): string | setHref(string href): void |
| `cvc` | `?string` | Optional | CVC is a unique set of 3 or 4 numbers on the back of the card. Our API checks to see if the CVC supplied matches the CVC held by the issuing bank.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `4`, *Pattern*: `[0-9]*$` | getCvc(): ?string | setCvc(?string cvc): void |
| `cvcSessionHref` | `?string` | Optional | Href to the Checkout session providing the Card Verification Code (CVC).__Note:__ Provide a value in `cvcSessionHref` or `cvc`, never both. | getCvcSessionHref(): ?string | setCvcSessionHref(?string cvcSessionHref): void |
| `routing` | [`?Routing`](../../doc/models/routing.md) | Optional | An object containing specific routing preferences. | getRouting(): ?Routing | setRouting(?Routing routing): void |

## Example (as JSON)

```json
{
  "href": "href6",
  "cvc": "123",
  "cvcSessionHref": "https://try.access.worldpay.com/sessions/eyJrIjoxLCJkIjoiNjQxbUsw...",
  "type": "token",
  "routing": {
    "preferredCardBrand": "amex"
  }
}
```

