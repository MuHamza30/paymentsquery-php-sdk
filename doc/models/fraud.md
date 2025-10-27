
# Fraud

Details of the outcome of the Fraud assessment

## Structure

`Fraud`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outcome` | [`?string(Outcome6Enum)`](../../doc/models/outcome-6-enum.md) | Optional | outcome of the fraud assessment. `highRisk` outcomes stop the transaction before payment. | getOutcome(): ?string | setOutcome(?string outcome): void |
| `score` | `?float` | Optional | The score calculated by the fraud assessment, set score thresholds are used to define lowRisk, highRisk and review outcomes | getScore(): ?float | setScore(?float score): void |

## Example (as JSON)

```json
{
  "score": 44.0,
  "outcome": "review"
}
```

