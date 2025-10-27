
# Payment Instrument 4

The payment instrument supplied in the authorization request.

## Structure

`PaymentInstrument4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type9Enum)`](../../doc/models/type-9-enum.md) | Optional | The type of payment instrument supplied in the authorization request. | getType(): ?string | setType(?string type): void |
| `card` | [`?Card`](../../doc/models/card.md) | Optional | An object that contains information about the card used. | getCard(): ?Card | setCard(?Card card): void |

## Example (as JSON)

```json
{
  "type": "card/plain",
  "card": {
    "number": {
      "cardBin": "cardBin8",
      "last4Digits": "last4Digits2"
    },
    "category": "commercial",
    "countryCode": "countryCode8",
    "expiryDate": {
      "month": 244,
      "year": 20
    },
    "issuerName": "issuerName6"
  }
}
```

