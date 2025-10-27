
# Token Creation

Use this object if you want to create a token after the payment. Can only be used with paymentInstrument.type: card/plain & checkout.

## Structure

`TokenCreation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required, Constant | **Value**: `'worldpay'` | getType(): string | setType(string type): void |
| `namespace` | `?string` | Optional | A namespace is used to group up to 16 cards, e.g. for one customer. A card can exist in more than one namespace.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64`, *Pattern*: `^[^_][^ &<]*$` | getNamespace(): ?string | setNamespace(?string namespace): void |
| `description` | `?string` | Optional | A description of your token. If not supplied, a default description is created for you.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255`, *Pattern*: `^[^&<]*$` | getDescription(): ?string | setDescription(?string description): void |

## Example (as JSON)

```json
{
  "type": "worldpay",
  "namespace": "namespace4",
  "description": "description8"
}
```

