
# Card Authorized Payment Response

## Structure

`CardAuthorizedPaymentResponse`

## Inherits From

[`DeviceDataResponse201`](../../doc/models/device-data-response-201.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentInstrument` | [`?PaymentsResponsePaymentInstrument`](../../doc/models/payments-response-payment-instrument.md) | Optional | - | getPaymentInstrument(): ?PaymentsResponsePaymentInstrument | setPaymentInstrument(?PaymentsResponsePaymentInstrument paymentInstrument): void |
| `updatedPaymentInstrument` | [`?UpdatedPaymentInstrument`](../../doc/models/updated-payment-instrument.md) | Optional | Details of the updated payment instrument. | getUpdatedPaymentInstrument(): ?UpdatedPaymentInstrument | setUpdatedPaymentInstrument(?UpdatedPaymentInstrument updatedPaymentInstrument): void |
| `issuer` | [`?Issuer`](../../doc/models/issuer.md) | Optional | An object containing information returned by the issuer. | getIssuer(): ?Issuer | setIssuer(?Issuer issuer): void |
| `riskFactors` | [`?(RiskFactor[])`](../../doc/models/risk-factor.md) | Optional | Any risk factors which have been identified for the authorization. This section will not appear if no risks are identified. | getRiskFactors(): ?array | setRiskFactors(?array riskFactors): void |
| `fraud` | [`?Fraud`](../../doc/models/fraud.md) | Optional | Details of the outcome of the Fraud assessment | getFraud(): ?Fraud | setFraud(?Fraud fraud): void |
| `threeDS` | [`?Verification`](../../doc/models/verification.md) | Optional | Details of the outcome of the 3DS authentication | getThreeDS(): ?Verification | setThreeDS(?Verification threeDS): void |
| `exemption` | [`?PaymentsExemption`](../../doc/models/payments-exemption.md) | Optional | An object containing information about the exemption. | getExemption(): ?PaymentsExemption | setExemption(?PaymentsExemption exemption): void |
| `schemeReference` | `?string` | Optional | An object containing information returned by the scheme. | getSchemeReference(): ?string | setSchemeReference(?string schemeReference): void |
| `token` | [`?Token`](../../doc/models/token.md) | Optional | Details of the token created | getToken(): ?Token | setToken(?Token token): void |
| `links` | [`?PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment | getLinks(): ?PaymentsLink | setLinks(?PaymentsLink links): void |
| `actions` | [`?AuthorizationActionList`](../../doc/models/authorization-action-list.md) | Optional | - | getActions(): ?AuthorizationActionList | setActions(?AuthorizationActionList actions): void |

## Example (as JSON)

```json
{
  "outcome": "authorized",
  "transactionReference": "transactionReference8",
  "paymentInstrument": {
    "type": "type0",
    "cardBin": "cardBin6",
    "lastFour": "lastFour4",
    "countryCode": "countryCode4",
    "expiryDate": {
      "year": 20,
      "month": 244
    }
  },
  "updatedPaymentInstrument": {
    "appliedNetworkToken": false,
    "type": "card/plain",
    "accountUpdaterMessage": "The merchant is not registered in the update program",
    "cardNumber": "cardNumber2",
    "cardBin": "cardBin2"
  },
  "issuer": {
    "authorizationCode": "authorizationCode8"
  },
  "riskFactors": [
    {
      "risk": "notSupplied",
      "detail": "address",
      "type": "cvc"
    },
    {
      "risk": "notSupplied",
      "detail": "address",
      "type": "cvc"
    },
    {
      "risk": "notSupplied",
      "detail": "address",
      "type": "cvc"
    }
  ],
  "fraud": {
    "outcome": "review(silentMode)",
    "score": 113.14
  }
}
```

