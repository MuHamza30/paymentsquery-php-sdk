
# Sent for Settlement Action List

## Structure

`SentForSettlementActionList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `refundPayment` | [`?PaymentsActionRefund`](../../doc/models/payments-action-refund.md) | Optional | Fully refund the payment. See [details](../payments-lifecycle/refund) | getRefundPayment(): ?PaymentsActionRefund | setRefundPayment(?PaymentsActionRefund refundPayment): void |
| `partiallyRefundPayment` | [`?PaymentsActionPartialRefund`](../../doc/models/payments-action-partial-refund.md) | Optional | Partially refund the payment. | getPartiallyRefundPayment(): ?PaymentsActionPartialRefund | setPartiallyRefundPayment(?PaymentsActionPartialRefund partiallyRefundPayment): void |

## Example (as JSON)

```json
{
  "refundPayment": {
    "href": "href6",
    "method": "method2"
  },
  "partiallyRefundPayment": {
    "href": "href6",
    "method": "method2"
  }
}
```

