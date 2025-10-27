
# Shipping

## Structure

`Shipping`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `method` | [`?string(MethodEnum)`](../../doc/models/method-enum.md) | Optional | The shipping method used. | getMethod(): ?string | setMethod(?string method): void |
| `timeFrame` | [`?string(TimeFrameEnum)`](../../doc/models/time-frame-enum.md) | Optional | - | getTimeFrame(): ?string | setTimeFrame(?string timeFrame): void |
| `email` | `?string` | Optional | The email address used for an electronic delivery.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `^.+@.+$` | getEmail(): ?string | setEmail(?string email): void |
| `phone` | `?string` | Optional | The phone number used for delivery.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `20`, *Pattern*: `^[0-9]*$` | getPhone(): ?string | setPhone(?string phone): void |
| `firstName` | `?string` | Optional | First name used on the shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name used on the shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` | getLastName(): ?string | setLastName(?string lastName): void |
| `address` | [`?PaymentsShippingAddress`](../../doc/models/payments-shipping-address.md) | Optional | - | getAddress(): ?PaymentsShippingAddress | setAddress(?PaymentsShippingAddress address): void |

## Example (as JSON)

```json
{
  "method": "store",
  "timeFrame": "electronic",
  "email": "email4",
  "phone": "phone2",
  "firstName": "firstName2"
}
```

