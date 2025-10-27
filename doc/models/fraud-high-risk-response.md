
# Fraud High Risk Response

## Structure

`FraudHighRiskResponse`

## Inherits From

[`PaymentsResponse202`](../../doc/models/payments-response-202.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `score` | `?float` | Optional | Percentage assessment score for the transaction. Higher the value the greater the assessed risk. The outcome value is based on the thresholds configured using this score.<br><br>**Constraints**: `>= 0`, `<= 100` | getScore(): ?float | setScore(?float score): void |
| `reason` | `?(string[])` | Optional | Short description of the reason for the outcome. A reason can be returned for any 'outcome', even lowRisk. | getReason(): ?array | setReason(?array reason): void |

## Example (as JSON)

```json
{
  "outcome": "fraudHighRisk",
  "transactionReference": "transactionReference0",
  "score": 100.0,
  "reason": [
    "reason2"
  ]
}
```

