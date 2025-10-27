
# Partial Settle Response

## Structure

`PartialSettleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(OutcomeEnum)`](../../doc/models/outcome-enum.md) | Optional | - | getOutcome(): ?string | setOutcome(?string outcome): void |
| `links` | [`?PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment | getLinks(): ?PaymentsLink | setLinks(?PaymentsLink links): void |
| `actions` | [`?PartialSettleActionList`](../../doc/models/partial-settle-action-list.md) | Optional | - | getActions(): ?PartialSettleActionList | setActions(?PartialSettleActionList actions): void |

## Example (as JSON)

```json
{
  "outcome": "sentForRefund",
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "_actions": {
    "refundPayment": {
      "href": "href6",
      "method": "method2"
    },
    "partiallyRefundPayment": {
      "href": "href6",
      "method": "method2"
    },
    "partiallySettlePayment": {
      "href": "href8",
      "method": "method0"
    },
    "cancelPayment": {
      "href": "href4",
      "method": "method4"
    }
  }
}
```

