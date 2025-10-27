
# Token Response Conflicts

## Structure

`TokenResponseConflicts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `conflictsExpiryDateTime` | `?string` | Optional | - | getConflictsExpiryDateTime(): ?string | setConflictsExpiryDateTime(?string conflictsExpiryDateTime): void |
| `schemeReference` | `?string` | Optional | - | getSchemeReference(): ?string | setSchemeReference(?string schemeReference): void |
| `paymentInstrument` | [`?ConflictPaymentInstrument`](../../doc/models/conflict-payment-instrument.md) | Optional | - | getPaymentInstrument(): ?ConflictPaymentInstrument | setPaymentInstrument(?ConflictPaymentInstrument paymentInstrument): void |

## Example (as JSON)

```json
{
  "conflictsExpiryDateTime": "conflictsExpiryDateTime4",
  "schemeReference": "schemeReference4",
  "paymentInstrument": {
    "type": "type0",
    "cardNumber": "cardNumber6",
    "cardHolderName": "cardHolderName4",
    "cardExpiryDate": {
      "year": 98,
      "month": 66
    },
    "billingAddress": {
      "address1": "address10",
      "address2": "address24",
      "address3": "address32",
      "postalCode": "postalCode6",
      "city": "city8",
      "state": "state2",
      "countryCode": "countryCode2"
    }
  }
}
```

