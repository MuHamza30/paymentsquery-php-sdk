
# Payments Recipient

An object containing information about the recipient of financial services. Required for MCC 6012 transactions in the Visa Europe region. The recipient may or may not be the cardholder.

Read more on how to set it up under our [__Financial Services__](/products/payments/enable-features/financial-services-mcc6012-mcc6051) guide.

## Structure

`PaymentsRecipient`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountReference` | `?string` | Optional | The account number of the recipient. Either a bank account number or a partial card number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10`, *Pattern*: `^[A-Za-z0-9]*$` | getAccountReference(): ?string | setAccountReference(?string accountReference): void |
| `lastName` | `?string` | Optional | The last name of the recipient.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22`, *Pattern*: `^[A-Za-z@!£*#$)(+\-_=.,/;:'"]*$` | getLastName(): ?string | setLastName(?string lastName): void |
| `address` | [`?PaymentsRecipientAddress`](../../doc/models/payments-recipient-address.md) | Optional | - | getAddress(): ?PaymentsRecipientAddress | setAddress(?PaymentsRecipientAddress address): void |
| `dateOfBirth` | `?DateTime` | Optional | Recipient's date of birth. | getDateOfBirth(): ?\DateTime | setDateOfBirth(?\DateTime dateOfBirth): void |

## Example (as JSON)

```json
{
  "accountReference": "accountReference6",
  "lastName": "lastName0",
  "address": {
    "postalCode": "postalCode8"
  },
  "dateOfBirth": "2016-03-13"
}
```

