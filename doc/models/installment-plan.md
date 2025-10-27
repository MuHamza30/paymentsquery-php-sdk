
# Installment Plan

Required only for `latinAmerica` installment type. Not allowed for `merchant` installment type.

## Structure

`InstallmentPlan`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `numberOfInstallments` | [`int`](../../doc/models/number.md) | Required | Number of installments that the requested amount should be broken into. | getNumberOfInstallments(): int | setNumberOfInstallments(int numberOfInstallments): void |

## Example (as JSON)

```json
{
  "numberOfInstallments": 252
}
```

