
# Customer

## Structure

`Customer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | Unique identifier used by the ecommerce system for the customer.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128` | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `firstName` | `?string` | Optional | Customer's first name.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Customer's last name.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` | getLastName(): ?string | setLastName(?string lastName): void |
| `phone` | `?string` | Optional | Customer's phone number.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `20`, *Pattern*: `^[0-9]*$` | getPhone(): ?string | setPhone(?string phone): void |
| `dateOfBirth` | `?DateTime` | Optional | Customer's date of birth. | getDateOfBirth(): ?\DateTime | setDateOfBirth(?\DateTime dateOfBirth): void |
| `email` | `?string` | Optional | Customers's email address used for the ecommerce account.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `^.+@.+$` | getEmail(): ?string | setEmail(?string email): void |
| `ipAddress` | `?string` | Optional | A unique identifier for your customer's physical location that<br>can be used by the issuer in risk analysis. Must be in IPv4 or IPv6 format.<br>E.g. 192.0.0.0. | getIpAddress(): ?string | setIpAddress(?string ipAddress): void |
| `documentReference` | `?string` | Optional | Required for domestic processing in some Latin American countries.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50`, *Pattern*: `^[-A-Za-z0-9_\-/\\*~+.,&()]*$` | getDocumentReference(): ?string | setDocumentReference(?string documentReference): void |

## Example (as JSON)

```json
{
  "customerId": "customerId2",
  "firstName": "firstName6",
  "lastName": "lastName2",
  "phone": "phone2",
  "dateOfBirth": "2016-03-13"
}
```

