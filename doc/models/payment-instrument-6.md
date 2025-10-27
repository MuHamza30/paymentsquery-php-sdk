
# Payment Instrument 6

An object that contains information about the payment type.

## Structure

`PaymentInstrument6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type12Enum)`](../../doc/models/type-12-enum.md) | Optional | An object that contains information about the payment type. | getType(): ?string | setType(?string type): void |
| `card` | [`?Card3`](../../doc/models/card-3.md) | Optional | An object that contains information about the card used. | getCard(): ?Card3 | setCard(?Card3 card): void |

## Example (as JSON)

```json
{
  "type": "card/networkToken+googlepay",
  "card": {
    "number": {
      "last4Digits": "last4Digits2"
    },
    "brand": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

