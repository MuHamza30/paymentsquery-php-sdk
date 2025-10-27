
# Payments Card on File Customer Agreement

## Structure

`PaymentsCardOnFileCustomerAgreement`

## Inherits From

[`PaymentsCustomerAgreement`](../../doc/models/payments-customer-agreement.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `storedCardUsage` | [`string(StoredCardUsageEnum)`](../../doc/models/stored-card-usage-enum.md) | Required | Set to `first` to store a card or `subsequent` to use a previously stored card. | getStoredCardUsage(): string | setStoredCardUsage(string storedCardUsage): void |

## Example (as JSON)

```json
{
  "type": "cardOnFile",
  "storedCardUsage": "first"
}
```

