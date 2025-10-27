
# Expiry Date

Contains your customer's card or token expiry date.

## Structure

`ExpiryDate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `year` | [`int`](../../doc/models/number.md) | Required | - | getYear(): int | setYear(int year): void |
| `month` | [`int`](../../doc/models/number.md) | Required | - | getMonth(): int | setMonth(int month): void |

## Example (as JSON)

```json
{
  "year": 2028,
  "month": 6
}
```

