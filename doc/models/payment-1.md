
# Payment 1

## Structure

`Payment1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lastEvent` | `?string` | Optional | The last event of a payment. Possible event values are:<ul><li>`Authorized`</li><li>`Refused`</li><li>`Sent for Cancellation`</li><li>`Sent for Refund`</li><li>`Sent for Settlement`</li><li>`Unknown`</li></ul> | getLastEvent(): ?string | setLastEvent(?string lastEvent): void |
| `paymentInstrument` | [`?PaymentInstrument6`](../../doc/models/payment-instrument-6.md) | Optional | An object that contains information about the payment type. | getPaymentInstrument(): ?PaymentInstrument6 | setPaymentInstrument(?PaymentInstrument6 paymentInstrument): void |
| `value` | [`?Value4`](../../doc/models/value-4.md) | Optional | An object that contains payment amount and currency. | getValue(): ?Value4 | setValue(?Value4 value): void |

## Example (as JSON)

```json
{
  "lastEvent": "lastEvent2",
  "paymentInstrument": {
    "type": "card/networkToken",
    "card": {
      "number": {
        "last4Digits": "last4Digits2"
      },
      "brand": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  },
  "value": {
    "amount": 18,
    "currency": "currency2"
  }
}
```

