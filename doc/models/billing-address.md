
# Billing Address

Contains the billing address information.

## Structure

`BillingAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address1` | `string` | Required | Address line 1<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress1(): string | setAddress1(string address1): void |
| `address2` | `?string` | Optional | Address line 2<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress2(): ?string | setAddress2(?string address2): void |
| `address3` | `?string` | Optional | Address line 3<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress3(): ?string | setAddress3(?string address3): void |
| `postalCode` | `?string` | Optional | Required for all countries except the following:            * IE<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `15` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `city` | `string` | Required | Address City<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getCity(): string | setCity(string city): void |
| `state` | `?string` | Optional | Address State<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `30` | getState(): ?string | setState(?string state): void |
| `countryCode` | `string` | Required | Must be provided in [ISO 3166-1 alpha-2 format](/products/reference/supported-countries-currencies#iso-country-codes). | getCountryCode(): string | setCountryCode(string countryCode): void |

## Example (as JSON)

```json
{
  "address1": "address14",
  "address2": "address28",
  "address3": "address36",
  "postalCode": "postalCode8",
  "city": "city6",
  "state": "state2",
  "countryCode": "countryCode8"
}
```

