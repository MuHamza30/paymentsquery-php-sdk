
# Payments Transfer Address

Sender's address.

## Structure

`PaymentsTransferAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address1` | `?string` | Optional | Must be supplied if `city` is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` | getAddress1(): ?string | setAddress1(?string address1): void |
| `address2` | `?string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` | getAddress2(): ?string | setAddress2(?string address2): void |
| `city` | `?string` | Optional | Must be supplied if `address1` is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` | getCity(): ?string | setCity(?string city): void |
| `postalCode` | `?string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `state` | `?string` | Optional | 1-3 alphanumeric characters and spaces.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `3`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` | getState(): ?string | setState(?string state): void |
| `countryCode` | `string` | Required | Country code in [ISO 3166-1 Alpha-2 format](/products/reference/supported-countries-currencies#iso-country-codes). | getCountryCode(): string | setCountryCode(string countryCode): void |

## Example (as JSON)

```json
{
  "address1": "address18",
  "address2": "address22",
  "city": "city0",
  "postalCode": "postalCode2",
  "state": "state6",
  "countryCode": "countryCode4"
}
```

