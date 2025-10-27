
# Card 1

An object that contains information about the card used.

## Structure

`Card1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `number` | [`?Number`](../../doc/models/number.md) | Optional | An object that contains information about the card number. | getNumber(): ?Number | setNumber(?Number number): void |
| `expiryDate` | [`?ExpiryDate1`](../../doc/models/expiry-date-1.md) | Optional | The expiry date of the card or network token (where the supplied paymentInstrument was `card/wallet+applepay`, `card/wallet+googlepay`, `card/networkToken`, `card/networkToken+applepay` or `card/networkToken+googlepay`). | getExpiryDate(): ?ExpiryDate1 | setExpiryDate(?ExpiryDate1 expiryDate): void |
| `fundingType` | [`?string(FundingTypeEnum)`](../../doc/models/funding-type-enum.md) | Optional | How the card is funded. | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `brand` | `?string` | Optional | The card brand that the transaction was processed with. Sometimes referred to as the network or scheme. | getBrand(): ?string | setBrand(?string brand): void |

## Example (as JSON)

```json
{
  "brand": "visa",
  "number": {
    "cardBin": "cardBin8",
    "last4Digits": "last4Digits2"
  },
  "expiryDate": {
    "month": 244,
    "year": 20
  },
  "fundingType": "credit"
}
```

