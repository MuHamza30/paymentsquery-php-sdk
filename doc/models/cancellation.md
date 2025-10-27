
# Cancellation

Configuration for when a payment is `sentForCancellation` automatically.

## Structure

`Cancellation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cvcNotMatched` | [`?string(CvcNotMatchedEnum)`](../../doc/models/cvc-not-matched-enum.md) | Optional | By default a payment will be `sentForCancellation` if the CVC is `notMatched`, set `disabled` to continue with `sentForSettlement`. | getCvcNotMatched(): ?string | setCvcNotMatched(?string cvcNotMatched): void |
| `avsNotMatched` | [`?string(AvsNotMatchedEnum)`](../../doc/models/avs-not-matched-enum.md) | Optional | By default a payment will be `sentForCancellation` if the `address` or `postcode` AVS is `notMatched`, set `disabled` to continue with `sentForSettlement`. | getAvsNotMatched(): ?string | setAvsNotMatched(?string avsNotMatched): void |

## Example (as JSON)

```json
{
  "cvcNotMatched": "enabled",
  "avsNotMatched": "enabled"
}
```

