
# Error

All Failed events return error object with name and message.

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | [`?string(NameEnum)`](../../doc/models/name-enum.md) | Optional | Example values are, | getName(): ?string | setName(?string name): void |
| `message` | [`?string(MessageEnum)`](../../doc/models/message-enum.md) | Optional | Example values are, | getMessage(): ?string | setMessage(?string message): void |

## Example (as JSON)

```json
{
  "name": "currencyIsNotSupported",
  "message": "Currency not supported"
}
```

