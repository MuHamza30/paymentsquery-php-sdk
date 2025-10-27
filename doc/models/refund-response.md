
# Refund Response

## Structure

`RefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(OutcomeEnum)`](../../doc/models/outcome-enum.md) | Optional | - | getOutcome(): ?string | setOutcome(?string outcome): void |
| `links` | [`?PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment | getLinks(): ?PaymentsLink | setLinks(?PaymentsLink links): void |

## Example (as JSON)

```json
{
  "outcome": "3dsChallenged",
  "_links": {
    "self": {
      "href": "href0"
    }
  }
}
```

