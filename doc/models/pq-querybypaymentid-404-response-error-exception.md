
# Pq Querybypaymentid 404 Response Error Exception

## Structure

`PqQuerybypaymentid404ResponseErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorName` | `?string` | Optional | - | getErrorName(): ?string | setErrorName(?string errorName): void |
| `message` | `?string` | Optional | - | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "errorName": "paymentNotFound",
  "message": "The payment you are trying to access does not exist."
}
```

