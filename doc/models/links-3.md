
# Links 3

Self link and next action links.The Next action links are dependent on the lastEvent, refer to 'query for historical payments Response' section for more details.

## Structure

`Links3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `self` | [`Self1`](../../doc/models/self-1.md) | Required | Self link to the page. | getSelf(): Self1 | setSelf(Self1 self): void |
| `paymentsCancel` | [`?PaymentsCancel`](../../doc/models/payments-cancel.md) | Optional | Next action links. | getPaymentsCancel(): ?PaymentsCancel | setPaymentsCancel(?PaymentsCancel paymentsCancel): void |
| `paymentsSettle` | [`?PaymentsSettle`](../../doc/models/payments-settle.md) | Optional | Next action links. | getPaymentsSettle(): ?PaymentsSettle | setPaymentsSettle(?PaymentsSettle paymentsSettle): void |
| `paymentsPartialSettle` | [`?PaymentsPartialSettle`](../../doc/models/payments-partial-settle.md) | Optional | Next action links. | getPaymentsPartialSettle(): ?PaymentsPartialSettle | setPaymentsPartialSettle(?PaymentsPartialSettle paymentsPartialSettle): void |

## Example (as JSON)

```json
{
  "self": {
    "href": "href0"
  },
  "payments:cancel": {
    "href": "href6"
  },
  "payments:settle": {
    "href": "href6"
  },
  "payments:partialSettle": {
    "href": "href0"
  }
}
```

