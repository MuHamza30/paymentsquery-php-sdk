
# Risk Factor

Any risk factors which have been identified for the authorization. This section will not appear if no risks are identified.

## Structure

`RiskFactor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `risk` | [`?string(RiskEnum)`](../../doc/models/risk-enum.md) | Optional | - | getRisk(): ?string | setRisk(?string risk): void |
| `detail` | [`?string(DetailEnum)`](../../doc/models/detail-enum.md) | Optional | - | getDetail(): ?string | setDetail(?string detail): void |
| `type` | [`?string(Type1Enum)`](../../doc/models/type-1-enum.md) | Optional | - | getType(): ?string | setType(?string type): void |

## Example (as JSON)

```json
{
  "risk": "notSupplied",
  "detail": "address",
  "type": "riskProfile"
}
```

