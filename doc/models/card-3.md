
# Card 3

An object that contains information about the card used.

## Structure

`Card3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `number` | [`?Number3`](../../doc/models/number-3.md) | Optional | An object that contains information about the card number. | getNumber(): ?Number3 | setNumber(?Number3 number): void |
| `brand` | `?array` | Optional | An object that contains information about the brand. The brand values can be Visa, Mastercard etc. | getBrand(): ?array | setBrand(?array brand): void |

## Example (as JSON)

```json
{
  "number": {
    "last4Digits": "last4Digits2"
  },
  "brand": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

