
# Pq Queryhistoricalpayments 400 Response Exception

## Structure

`PqQueryhistoricalpayments400ResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorName` | `string` | Required | The type of error. | getErrorName(): string | setErrorName(string errorName): void |
| `message` | `string` | Required | A description of the error | getMessage(): string | setMessage(string message): void |

## Example (as JSON)

```json
{
  "errorName": "entityIsNotConfigured",
  "message": "Entity is not configured to use this resource"
}
```

