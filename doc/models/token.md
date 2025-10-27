
# Token

Details of the token created

## Structure

`Token`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `href` | `?string` | Optional | - | getHref(): ?string | setHref(?string href): void |
| `tokenId` | `?string` | Optional | - | getTokenId(): ?string | setTokenId(?string tokenId): void |
| `tokenExpiryDateTime` | `?string` | Optional | - | getTokenExpiryDateTime(): ?string | setTokenExpiryDateTime(?string tokenExpiryDateTime): void |
| `cardNumber` | `?string` | Optional | - | getCardNumber(): ?string | setCardNumber(?string cardNumber): void |
| `cardHolderName` | `?string` | Optional | - | getCardHolderName(): ?string | setCardHolderName(?string cardHolderName): void |
| `cardExpiry` | [`?ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. | getCardExpiry(): ?ExpiryDate | setCardExpiry(?ExpiryDate cardExpiry): void |
| `bin` | `?string` | Optional | - | getBin(): ?string | setBin(?string bin): void |
| `fundingType` | `?string` | Optional | - | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `countryCode` | `?string` | Optional | - | getCountryCode(): ?string | setCountryCode(?string countryCode): void |
| `schemeReference` | `?string` | Optional | - | getSchemeReference(): ?string | setSchemeReference(?string schemeReference): void |
| `conflicts` | [`?TokenResponseConflicts`](../../doc/models/token-response-conflicts.md) | Optional | - | getConflicts(): ?TokenResponseConflicts | setConflicts(?TokenResponseConflicts conflicts): void |

## Example (as JSON)

```json
{
  "href": "https://try.access.worldpay.com/tokens/eyJrIjoxLCJkIjoiUW5rZHBXZDZ1MzBBY0I0MTVJQUdPeGE3ZkFobE1lTjJyYk05eDZxQUJ2RT0ifQ",
  "tokenId": "9997095516055002467",
  "tokenExpiryDateTime": "04/12/2024 11:49:56",
  "cardNumber": "4000********1091",
  "cardHolderName": "Sherlock Holmes",
  "bin": "400000",
  "fundingType": "debit",
  "schemeReference": "060720116005060"
}
```

