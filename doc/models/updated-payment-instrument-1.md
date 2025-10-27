
# Updated Payment Instrument 1

The payment instrument supplied in the authorization request.

## Structure

`UpdatedPaymentInstrument1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type10Enum)`](../../doc/models/type-10-enum.md) | Optional | The type of payment instrument supplied in the authorization request. | getType(): ?string | setType(?string type): void |
| `card` | [`?Card1`](../../doc/models/card-1.md) | Optional | An object that contains information about the card used. | getCard(): ?Card1 | setCard(?Card1 card): void |
| `accountUpdaterMessage` | [`?string(AccountUpdaterMessage1Enum)`](../../doc/models/account-updater-message-1-enum.md) | Optional | Details on the type of payment instrument update. | getAccountUpdaterMessage(): ?string | setAccountUpdaterMessage(?string accountUpdaterMessage): void |

## Example (as JSON)

```json
{
  "type": "card/networkToken",
  "card": {
    "number": {
      "cardBin": "cardBin8",
      "last4Digits": "last4Digits2"
    },
    "expiryDate": {
      "month": 244,
      "year": 20
    },
    "fundingType": "chargeCard",
    "brand": "brand0"
  },
  "accountUpdaterMessage": "The issuing bank does not participate in the update program"
}
```

