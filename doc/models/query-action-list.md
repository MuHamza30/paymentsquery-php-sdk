
# Query Action List

## Structure

`QueryActionList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cancelPayment` | [`?PaymentsActionCancel`](../../doc/models/payments-action-cancel.md) | Optional | Cancel the payment. See [details](../payments-lifecycle/cancel) | getCancelPayment(): ?PaymentsActionCancel | setCancelPayment(?PaymentsActionCancel cancelPayment): void |
| `partiallySettlePayment` | [`?PaymentsActionPartialSettle`](../../doc/models/payments-action-partial-settle.md) | Optional | Partially settle the payment. See [details](../payments-lifecycle/partialsettle) including what to add in the request body. | getPartiallySettlePayment(): ?PaymentsActionPartialSettle | setPartiallySettlePayment(?PaymentsActionPartialSettle partiallySettlePayment): void |
| `settlePayment` | [`?PaymentsActionSettle`](../../doc/models/payments-action-settle.md) | Optional | Fully settle the payment. See [details](../payments-lifecycle/settle) | getSettlePayment(): ?PaymentsActionSettle | setSettlePayment(?PaymentsActionSettle settlePayment): void |
| `refundPayment` | [`?PaymentsActionRefund`](../../doc/models/payments-action-refund.md) | Optional | Fully refund the payment. See [details](../payments-lifecycle/refund) | getRefundPayment(): ?PaymentsActionRefund | setRefundPayment(?PaymentsActionRefund refundPayment): void |
| `partiallyRefundPayment` | [`?PaymentsActionPartialRefund`](../../doc/models/payments-action-partial-refund.md) | Optional | Partially refund the payment. | getPartiallyRefundPayment(): ?PaymentsActionPartialRefund | setPartiallyRefundPayment(?PaymentsActionPartialRefund partiallyRefundPayment): void |

## Example (as JSON)

```json
{
  "cancelPayment": {
    "href": "href4",
    "method": "method4"
  },
  "partiallySettlePayment": {
    "href": "href8",
    "method": "method0"
  },
  "settlePayment": {
    "href": "href4",
    "method": "method4"
  },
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

