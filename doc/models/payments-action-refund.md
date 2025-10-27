
# Payments Action Refund

Fully refund the payment. See [details](../payments-lifecycle/refund)

## Structure

`PaymentsActionRefund`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `href` | `?string` | Optional | - | getHref(): ?string | setHref(?string href): void |
| `method` | `?string` | Optional | **Default**: `'POST'` | getMethod(): ?string | setMethod(?string method): void |

## Example (as JSON)

```json
{
  "method": "POST",
  "href": "href8"
}
```

