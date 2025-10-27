
# Routing

An object containing specific routing preferences.

## Structure

`Routing`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `preferredCardBrand` | [`?string(PreferredCardBrandEnum)`](../../doc/models/preferred-card-brand-enum.md) | Optional | Specifies your customer's preferred card brand to be used for the transaction using a co-badged card. | getPreferredCardBrand(): ?string | setPreferredCardBrand(?string preferredCardBrand): void |

## Example (as JSON)

```json
{
  "preferredCardBrand": "cartesBancaires"
}
```

