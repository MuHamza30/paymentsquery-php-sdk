
# Payments Instruction

An object that contains all information related to the payment and API configurations.

## Structure

`PaymentsInstruction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `method` | `?string` | Optional | - | getMethod(): ?string | setMethod(?string method): void |
| `paymentInstrument` | [PaymentsCardPlainPaymentInstrument](../../doc/models/payments-card-plain-payment-instrument.md)\|[SessionPaymentInstrument](../../doc/models/session-payment-instrument.md)\|[TokenPaymentInstrument](../../doc/models/token-payment-instrument.md)\|[WalletPaymentInstrument](../../doc/models/wallet-payment-instrument.md) | Required | This is a container for any-of cases. | getPaymentInstrument(): | setPaymentInstrument( paymentInstrument): void |
| `narrative` | [`Narrative`](../../doc/models/narrative.md) | Required | The text that appears on your customer's statement. Used to identify the merchant. | getNarrative(): Narrative | setNarrative(Narrative narrative): void |
| `tokenCreation` | [`?TokenCreation`](../../doc/models/token-creation.md) | Optional | Use this object if you want to create a token after the payment. Can only be used with paymentInstrument.type: card/plain & checkout. | getTokenCreation(): ?TokenCreation | setTokenCreation(?TokenCreation tokenCreation): void |
| `value` | [`Value`](../../doc/models/value.md) | Required | - | getValue(): Value | setValue(Value value): void |
| `debtRepayment` | `?bool` | Optional | A flag which identifies a payment as being for the purpose of repaying a debt. | getDebtRepayment(): ?bool | setDebtRepayment(?bool debtRepayment): void |
| `fraud` | [`?PaymentsFraud`](../../doc/models/payments-fraud.md) | Optional | Fraud assessment to detect potential fraud and prevent the transaction from proceeding.<br><br>Read more on how to set it up under our [__Fraud Assessment__](/products/payments/enable-features/fraud-assessment) guide. | getFraud(): ?PaymentsFraud | setFraud(?PaymentsFraud fraud): void |
| `threeDS` | [`?PaymentsThreeDS`](../../doc/models/payments-three-ds.md) | Optional | An object containing 3DS authentication preferences.<br><br>Read more on how to set it up under our [__3DS Authentication__](/products/payments/enable-features/3ds-authentication) guide. | getThreeDS(): ?PaymentsThreeDS | setThreeDS(?PaymentsThreeDS threeDS): void |
| `exemption` | [`?Exemption`](../../doc/models/exemption.md) | Optional | An object used to request or specify an SCA Exemption.<br><br>Read more on how to set it up under our [__SCA Exemptions__](/products/payments/enable-features/sca-exemptions) guide. | getExemption(): ?Exemption | setExemption(?Exemption exemption): void |
| `settlement` | [`?Settlement`](../../doc/models/settlement.md) | Optional | Automatically settle a payment following authorization. If any of the AVS/CVC response riskFactors are marked as `notMatched` the payment will be `sentForCancellation` automatically.<br><br>Read more on how to set it up under our [__Auto Settlement__](/products/payments/enable-features/auto-settlement) guide. | getSettlement(): ?Settlement | setSettlement(?Settlement settlement): void |
| `customer` | [`?Customer`](../../doc/models/customer.md) | Optional | - | getCustomer(): ?Customer | setCustomer(?Customer customer): void |
| `shipping` | [`?Shipping`](../../doc/models/shipping.md) | Optional | - | getShipping(): ?Shipping | setShipping(?Shipping shipping): void |
| `customerAgreement` | [PaymentsCardOnFileCustomerAgreement](../../doc/models/payments-card-on-file-customer-agreement.md)\|[PaymentsInstallmentCustomerAgreement](../../doc/models/payments-installment-customer-agreement.md)\|[PaymentsSubscriptionCustomerAgreement](../../doc/models/payments-subscription-customer-agreement.md)\|[PaymentsUnscheduledCustomerAgreement](../../doc/models/payments-unscheduled-customer-agreement.md)\|null | Optional | This is a container for any-of cases. | getCustomerAgreement(): | setCustomerAgreement( customerAgreement): void |
| `recipient` | [`?PaymentsRecipient`](../../doc/models/payments-recipient.md) | Optional | An object containing information about the recipient of financial services. Required for MCC 6012 transactions in the Visa Europe region. The recipient may or may not be the cardholder.<br><br>Read more on how to set it up under our [__Financial Services__](/products/payments/enable-features/financial-services-mcc6012-mcc6051) guide. | getRecipient(): ?PaymentsRecipient | setRecipient(?PaymentsRecipient recipient): void |
| `consumerBillPayment` | `?bool` | Optional | An attribute that identifies a bill payment paid by providers on behalf of consumers. If you are registered with Visa as a Consumer of the Bill Payment Service (CBPS), you must set this to `true` for any payments associated with the CBPS. | getConsumerBillPayment(): ?bool | setConsumerBillPayment(?bool consumerBillPayment): void |
| `requestAccountUpdater` | `?bool` | Optional | Allows you to request a real-time account update (Visa cards only) when using a previously stored card. You can only use this on subsequent card requests. | getRequestAccountUpdater(): ?bool | setRequestAccountUpdater(?bool requestAccountUpdater): void |

## Example (as JSON)

```json
{
  "paymentInstrument": {
    "cardNumber": "4000000000001091",
    "cardHolderName": "Sherlock Holmes",
    "expiryDate": {
      "year": 2028,
      "month": 6
    },
    "cvc": "123",
    "type": "plain",
    "billingAddress": {
      "address1": "address10",
      "address2": "address24",
      "address3": "address32",
      "postalCode": "postalCode6",
      "city": "city8",
      "state": "state2",
      "countryCode": "countryCode2"
    },
    "routing": {
      "preferredCardBrand": "amex"
    }
  },
  "narrative": {
    "line1": "line18",
    "line2": "line20"
  },
  "value": {
    "currency": "USD",
    "amount": 250
  },
  "method": "PaymentsInstruction",
  "tokenCreation": {
    "type": "type6",
    "namespace": "namespace8",
    "description": "description4"
  },
  "debtRepayment": false,
  "fraud": {
    "type": "type6",
    "silentMode": false,
    "tmxSessionId": "tmxSessionId0",
    "custom": {
      "number1": 30,
      "number2": 56,
      "number3": 50,
      "number4": 192,
      "number5": 218
    }
  },
  "threeDS": {
    "type": "type8",
    "mode": "mode0",
    "challenge": {
      "returnUrl": "returnUrl6",
      "windowSize": "250x400",
      "preference": "noPreference"
    },
    "deviceData": {
      "acceptHeader": "acceptHeader4",
      "userAgentHeader": "userAgentHeader4",
      "browserLanguage": "browserLanguage4",
      "browserJavaEnabled": false,
      "browserColorDepth": "16",
      "browserScreenHeight": 114,
      "browserScreenWidth": 118
    },
    "exemptionOnOutage": false,
    "previousSuspiciousActivity": false,
    "userType": "thirdPartyAuthentication",
    "accountHistory": {
      "createdAt": "createdAt2",
      "modifiedAt": "modifiedAt2",
      "passwordModifiedAt": "passwordModifiedAt0",
      "paymentAccountEnrolledAt": "paymentAccountEnrolledAt2"
    },
    "reorder": false
  }
}
```

