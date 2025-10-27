
# Payments Payment Facilitator

An object containing Payment Facilitator information. This information is required for every authorization [__only if you are a Payment Facilitator__](/products/payments/enable-features/payment-facilitator)

## Structure

`PaymentsPaymentFacilitator`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `schemeId` | `string` | Required | Your payment facilitator ID received from Mastercard, Visa and Amex.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `11`, *Pattern*: `[0-9]*$` | getSchemeId(): string | setSchemeId(string schemeId): void |
| `independentSalesOrganizationId` | `?string` | Optional | Independent Sales Organization (ISO) ID provided by Mastercard.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `11`, *Pattern*: `[0-9]*$` | getIndependentSalesOrganizationId(): ?string | setIndependentSalesOrganizationId(?string independentSalesOrganizationId): void |
| `subMerchant` | [`PaymentsSubMerchant`](../../doc/models/payments-sub-merchant.md) | Required | Your sub-merchant's details. | getSubMerchant(): PaymentsSubMerchant | setSubMerchant(PaymentsSubMerchant subMerchant): void |

## Example (as JSON)

```json
{
  "schemeId": "12345678901",
  "independentSalesOrganizationId": "12345678901",
  "subMerchant": {
    "name": "Merchant Plc",
    "reference": "123456789012345",
    "address": {
      "postalCode": "SW1 1AA",
      "street": "221B Baker Street",
      "city": "London",
      "state": "GB",
      "countryCode": "GB"
    },
    "phoneNumber": "987-65-4321",
    "taxReference": "987-65-4321",
    "email": "email@example.com"
  }
}
```

