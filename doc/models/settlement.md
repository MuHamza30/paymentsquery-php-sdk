
# Settlement

Automatically settle a payment following authorization. If any of the AVS/CVC response riskFactors are marked as `notMatched` the payment will be `sentForCancellation` automatically.

Read more on how to set it up under our [__Auto Settlement__](/products/payments/enable-features/auto-settlement) guide.

## Structure

`Settlement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `auto` | `bool` | Required | - | getAuto(): bool | setAuto(bool auto): void |
| `cancelOn` | [`?Cancellation`](../../doc/models/cancellation.md) | Optional | Configuration for when a payment is `sentForCancellation` automatically. | getCancelOn(): ?Cancellation | setCancelOn(?Cancellation cancelOn): void |

## Example (as JSON)

```json
{
  "auto": false,
  "cancelOn": {
    "cvcNotMatched": "enabled",
    "avsNotMatched": "enabled"
  }
}
```

