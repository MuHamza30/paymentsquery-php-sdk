
# Number

An object that contains information about the card number.

## Structure

`Number`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cardBin` | `?string` | Optional | The card BIN (Bank Identification Number) is the first 6 or 8 digits of the card number, and can be used to identify the card issuer, the card brand(s) (eg Visa, Cartes Bancaires), and the country. Card BINs are used to route transactions, check card capabilities, and in fraud assessments.<br><br>**Constraints**: *Pattern*: `^[0-9*]+$` | getCardBin(): ?string | setCardBin(?string cardBin): void |
| `last4Digits` | `?string` | Optional | The last four digits of the card. Some characters may be obfuscated with a `*` if the PAN length is less than 16 characters.<br><br>**Constraints**: *Pattern*: `^[0-9*]+$` | getLast4Digits(): ?string | setLast4Digits(?string last4Digits): void |

## Example (as JSON)

```json
{
  "cardBin": "444433",
  "last4Digits": "1111"
}
```

