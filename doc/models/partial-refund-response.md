
# Partial Refund Response

## Structure

`PartialRefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(OutcomeEnum)`](../../doc/models/outcome-enum.md) | Optional | - | getOutcome(): ?string | setOutcome(?string outcome): void |
| `links` | [`?PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment | getLinks(): ?PaymentsLink | setLinks(?PaymentsLink links): void |
| `actions` | [`?PartialRefundActionList`](../../doc/models/partial-refund-action-list.md) | Optional | - | getActions(): ?PartialRefundActionList | setActions(?PartialRefundActionList actions): void |

## Example (as JSON)

```json
{
  "outcome": "authorized",
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "_actions": {
    "partiallyRefundPayment": {
      "href": "href6",
      "method": "method2"
    }
  }
}
```

