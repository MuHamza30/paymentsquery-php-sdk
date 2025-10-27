
# Account History

Customer account history.

## Structure

`AccountHistory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdAt` | `?string` | Optional | Date the customer account was created. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `modifiedAt` | `?string` | Optional | Date the customer account was last modified. | getModifiedAt(): ?string | setModifiedAt(?string modifiedAt): void |
| `passwordModifiedAt` | `?string` | Optional | Date the password for the customer account was last modified. | getPasswordModifiedAt(): ?string | setPasswordModifiedAt(?string passwordModifiedAt): void |
| `paymentAccountEnrolledAt` | `?string` | Optional | Date the payment account was added to the cardholder account. | getPaymentAccountEnrolledAt(): ?string | setPaymentAccountEnrolledAt(?string paymentAccountEnrolledAt): void |

## Example (as JSON)

```json
{
  "createdAt": "createdAt2",
  "modifiedAt": "modifiedAt2",
  "passwordModifiedAt": "passwordModifiedAt0",
  "paymentAccountEnrolledAt": "paymentAccountEnrolledAt2"
}
```

