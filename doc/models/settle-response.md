
# Settle Response

## Structure

`SettleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(OutcomeEnum)`](../../doc/models/outcome-enum.md) | Optional | - | getOutcome(): ?string | setOutcome(?string outcome): void |
| `links` | [`?PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment | getLinks(): ?PaymentsLink | setLinks(?PaymentsLink links): void |
| `actions` | [`?SettleActionList`](../../doc/models/settle-action-list.md) | Optional | - | getActions(): ?SettleActionList | setActions(?SettleActionList actions): void |

## Example (as JSON)

```json
{
  "outcome": "sentForSettlement",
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
    }
  }
}
```

