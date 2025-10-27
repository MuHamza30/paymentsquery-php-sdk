
# Payments Shipping Address

## Structure

`PaymentsShippingAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address1` | `string` | Required | Address line 1<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress1(): string | setAddress1(string address1): void |
| `address2` | `?string` | Optional | Address line 2<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress2(): ?string | setAddress2(?string address2): void |
| `address3` | `?string` | Optional | Address line 3<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80` | getAddress3(): ?string | setAddress3(?string address3): void |
| `postalCode` | `string` | Required | Address PostalCode<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `15` | getPostalCode(): string | setPostalCode(string postalCode): void |
| `city` | `string` | Required | Address City<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getCity(): string | setCity(string city): void |
| `state` | `?string` | Optional | Address State<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `30` | getState(): ?string | setState(?string state): void |
| `countryCode` | `string` | Required | The supported ISO 3166-1 alpha-2 country code | getCountryCode(): string | setCountryCode(string countryCode): void |

## Example (as JSON)

```json
{
  "address1": "address12",
  "address2": "address22",
  "address3": "address30",
  "postalCode": "postalCode8",
  "city": "city0",
  "state": "state4",
  "countryCode": "countryCode4"
}
```

