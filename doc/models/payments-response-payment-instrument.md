
# Payments Response Payment Instrument

## Structure

`PaymentsResponsePaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `cardBin` | `?string` | Optional | - | getCardBin(): ?string | setCardBin(?string cardBin): void |
| `lastFour` | `?string` | Optional | - | getLastFour(): ?string | setLastFour(?string lastFour): void |
| `countryCode` | `?string` | Optional | - | getCountryCode(): ?string | setCountryCode(?string countryCode): void |
| `expiryDate` | [`?ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. | getExpiryDate(): ?ExpiryDate | setExpiryDate(?ExpiryDate expiryDate): void |
| `cardBrand` | `?string` | Optional | - | getCardBrand(): ?string | setCardBrand(?string cardBrand): void |
| `fundingType` | `?string` | Optional | - | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `category` | `?string` | Optional | - | getCategory(): ?string | setCategory(?string category): void |
| `issuerName` | `?string` | Optional | - | getIssuerName(): ?string | setIssuerName(?string issuerName): void |
| `paymentAccountReference` | `?string` | Optional | - | getPaymentAccountReference(): ?string | setPaymentAccountReference(?string paymentAccountReference): void |

## Example (as JSON)

```json
{
  "type": "type6",
  "cardBin": "cardBin0",
  "lastFour": "lastFour0",
  "countryCode": "countryCode0",
  "expiryDate": {
    "year": 20,
    "month": 244
  }
}
```

