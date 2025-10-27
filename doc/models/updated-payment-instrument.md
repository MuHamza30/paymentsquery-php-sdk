
# Updated Payment Instrument

Details of the updated payment instrument.

## Structure

`UpdatedPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `appliedNetworkToken` | `?bool` | Optional | Returned if the payment instrument was swapped for a network token. | getAppliedNetworkToken(): ?bool | setAppliedNetworkToken(?bool appliedNetworkToken): void |
| `type` | [`?string(TypeEnum)`](../../doc/models/type-enum.md) | Optional | - | getType(): ?string | setType(?string type): void |
| `accountUpdaterMessage` | [`?string(AccountUpdaterMessageEnum)`](../../doc/models/account-updater-message-enum.md) | Optional | Details on the type of payment instrument update. | getAccountUpdaterMessage(): ?string | setAccountUpdaterMessage(?string accountUpdaterMessage): void |
| `cardNumber` | `?string` | Optional | - | getCardNumber(): ?string | setCardNumber(?string cardNumber): void |
| `cardBin` | `?string` | Optional | The updated card BIN (Bank Identification Number). | getCardBin(): ?string | setCardBin(?string cardBin): void |
| `lastFour` | `?string` | Optional | The four digits of the updated card. Some characters may be obfuscated with a * if the PAN length is less than 16 characters. | getLastFour(): ?string | setLastFour(?string lastFour): void |
| `expiryDate` | [`?ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. | getExpiryDate(): ?ExpiryDate | setExpiryDate(?ExpiryDate expiryDate): void |
| `cardBrand` | `?string` | Optional | The brand of the updated card. In rare circumstances a card may be reissued under a different brand. | getCardBrand(): ?string | setCardBrand(?string cardBrand): void |
| `fundingType` | `?string` | Optional | How the card is funded. | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `countryCode` | `?string` | Optional | - | getCountryCode(): ?string | setCountryCode(?string countryCode): void |

## Example (as JSON)

```json
{
  "type": "card/plain+masked",
  "accountUpdaterMessage": "The account number was changed",
  "cardBin": "444433",
  "lastFour": "1111",
  "appliedNetworkToken": false,
  "cardNumber": "cardNumber0"
}
```

