
# Wallet Payment Instrument

## Structure

`WalletPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required, Constant | The type of instrument.<br><br>**Value**: `'encrypted'` | getType(): string | setType(string type): void |
| `walletToken` | `string` | Required | - | getWalletToken(): string | setWalletToken(string walletToken): void |
| `billingAddress` | [`?BillingAddress`](../../doc/models/billing-address.md) | Optional | Contains the billing address information. | getBillingAddress(): ?BillingAddress | setBillingAddress(?BillingAddress billingAddress): void |

## Example (as JSON)

```json
{
  "type": "encrypted",
  "walletToken": "walletToken8",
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
```

