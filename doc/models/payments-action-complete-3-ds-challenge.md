
# Payments Action Complete 3 Ds Challenge

Resume the payment following the 3DS challenge being completed by the customer. See [details](../3ds-actions/complete3dschallenge)

## Structure

`PaymentsActionComplete3dsChallenge`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `href` | `?string` | Optional | - | getHref(): ?string | setHref(?string href): void |
| `method` | `?string` | Optional | **Default**: `'POST'` | getMethod(): ?string | setMethod(?string method): void |

## Example (as JSON)

```json
{
  "method": "POST",
  "href": "href2"
}
```

