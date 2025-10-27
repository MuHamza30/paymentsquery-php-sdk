
# Payments Exemption

An object containing information about the exemption.

## Structure

`PaymentsExemption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `granted` | `?bool` | Optional | Was an exemption returned by Worldpay's TRA assessment. | getGranted(): ?bool | setGranted(?bool granted): void |
| `placement` | [`?string(PlacementEnum)`](../../doc/models/placement-enum.md) | Optional | Indicates whether the exemption has been placed in a payment authorization request or 3DS authentication request. | getPlacement(): ?string | setPlacement(?string placement): void |
| `type` | [`?string(Type2Enum)`](../../doc/models/type-2-enum.md) | Optional | The type of applied exemption. | getType(): ?string | setType(?string type): void |
| `result` | [`?string(ResultEnum)`](../../doc/models/result-enum.md) | Optional | The result of the exemption placement request. | getResult(): ?string | setResult(?string result): void |
| `reason` | [`?string(ReasonEnum)`](../../doc/models/reason-enum.md) | Optional | The reason returned by the card issuer. | getReason(): ?string | setReason(?string reason): void |

## Example (as JSON)

```json
{
  "granted": false,
  "placement": "authorization",
  "type": "lowRisk",
  "result": "honored",
  "reason": "unsupportedAcquirer"
}
```

