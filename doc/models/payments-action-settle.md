
# Payments Action Settle

Fully settle the payment. See [details](../payments-lifecycle/settle)

## Structure

`PaymentsActionSettle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `href` | `?string` | Optional | - | getHref(): ?string | setHref(?string href): void |
| `method` | `?string` | Optional | **Default**: `'POST'` | getMethod(): ?string | setMethod(?string method): void |

## Example (as JSON)

```json
{
  "method": "POST",
  "href": "href4"
}
```

