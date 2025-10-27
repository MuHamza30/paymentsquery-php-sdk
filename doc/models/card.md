
# Card

An object that contains information about the card used.

## Structure

`Card`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `number` | [`?Number`](../../doc/models/number.md) | Optional | An object that contains information about the card number. | getNumber(): ?Number | setNumber(?Number number): void |
| `category` | [`?string(CategoryEnum)`](../../doc/models/category-enum.md) | Optional | Whether the card is classed as a consumer card or a card for commercial use. | getCategory(): ?string | setCategory(?string category): void |
| `countryCode` | `?string` | Optional | The [ISO 3166-1 Alpha-2 format](/products/reference/supported-countries-currencies#iso-country-codes) country code that the card was issued in. May return `N/A` where the country is unknown.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]+$` | getCountryCode(): ?string | setCountryCode(?string countryCode): void |
| `expiryDate` | [`?ExpiryDate1`](../../doc/models/expiry-date-1.md) | Optional | The expiry date of the card or network token (where the supplied paymentInstrument was `card/wallet+applepay`, `card/wallet+googlepay`, `card/networkToken`, `card/networkToken+applepay` or `card/networkToken+googlepay`). | getExpiryDate(): ?ExpiryDate1 | setExpiryDate(?ExpiryDate1 expiryDate): void |
| `issuerName` | `?string` | Optional | The name of the card issuer. | getIssuerName(): ?string | setIssuerName(?string issuerName): void |
| `fundingType` | [`?string(FundingTypeEnum)`](../../doc/models/funding-type-enum.md) | Optional | How the card is funded. | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `brand` | `?string` | Optional | The card brand that the transaction was processed with. Sometimes referred to as the network or scheme. | getBrand(): ?string | setBrand(?string brand): void |
| `paymentAccountReference` | `?string` | Optional | The payment account reference (PAR) is a non-financial reference that uniquely identifies the underlying cardholder account. This allows you to correlate payments made from the same account with differing instruments (e.g. `card/plain` and `card/wallet+applepay`), where the same account funds the transaction. A PAR cannot be used to initiate a payment. | getPaymentAccountReference(): ?string | setPaymentAccountReference(?string paymentAccountReference): void |

## Example (as JSON)

```json
{
  "countryCode": "GB",
  "issuerName": "AN ISSUING BANK LTD",
  "brand": "visa",
  "paymentAccountReference": "Q1HJZ28RKA1EBL470G9XYG90R5D3E",
  "number": {
    "cardBin": "cardBin8",
    "last4Digits": "last4Digits2"
  },
  "category": "commercial",
  "expiryDate": {
    "month": 244,
    "year": 20
  }
}
```

