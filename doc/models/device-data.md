
# Device Data

An object containing device data for 3DS & Fraud assessment.

## Structure

`DeviceData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `acceptHeader` | `string` | Required | Used by the issuer to check if the customer's browser is compatible with the issuer 3DS challenge display.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2048` | getAcceptHeader(): string | setAcceptHeader(string acceptHeader): void |
| `userAgentHeader` | `string` | Required | Used by issuers as part of risk analysis and correctly displaying the challenge. Must conform to RFC 7321.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2048` | getUserAgentHeader(): string | setUserAgentHeader(string userAgentHeader): void |
| `browserLanguage` | `?string` | Optional | Your customer's browser language that can be used by the issuer in risk analysis. Must conform to the language tags defined by IETF. E.g. en-GB, fr-FR.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `8` | getBrowserLanguage(): ?string | setBrowserLanguage(?string browserLanguage): void |
| `browserJavaEnabled` | `?bool` | Optional | Defines whether Java is enabled on your customers browser. | getBrowserJavaEnabled(): ?bool | setBrowserJavaEnabled(?bool browserJavaEnabled): void |
| `browserColorDepth` | [`?string(BrowserColorDepthEnum)`](../../doc/models/browser-color-depth-enum.md) | Optional | The color depth of your customers browser | getBrowserColorDepth(): ?string | setBrowserColorDepth(?string browserColorDepth): void |
| `browserScreenHeight` | [`?int`](../../doc/models/number.md) | Optional | Defines the pixel height of the customers browser. | getBrowserScreenHeight(): ?int | setBrowserScreenHeight(?int browserScreenHeight): void |
| `browserScreenWidth` | [`?int`](../../doc/models/number.md) | Optional | Defines the pixel width of the customers browser. | getBrowserScreenWidth(): ?int | setBrowserScreenWidth(?int browserScreenWidth): void |
| `timeZone` | `?string` | Optional | Time zone offset in minutes between UTC and your customer's browser local time.  <br>Example time zone offset values in minutes:  <br>If UTC -5 hours:  <br>`300`  <br>`+300`  <br>If UTC +5 hours:  <br>`-300`<br><br>**Constraints**: *Pattern*: `^[+-]?\d{1,4}$` | getTimeZone(): ?string | setTimeZone(?string timeZone): void |
| `browserJavascriptEnabled` | `?bool` | Optional | Defines whether Javascript is enabled on your customers browser. | getBrowserJavascriptEnabled(): ?bool | setBrowserJavascriptEnabled(?bool browserJavascriptEnabled): void |
| `channel` | [`?string(ChannelEnum)`](../../doc/models/channel-enum.md) | Optional | Determines the channel that the transaction came through. `native` should only be set if using the Cardinal 3DS SDK (iOS/Android) | getChannel(): ?string | setChannel(?string channel): void |

## Example (as JSON)

```json
{
  "acceptHeader": "acceptHeader2",
  "userAgentHeader": "userAgentHeader2",
  "browserLanguage": "browserLanguage2",
  "browserJavaEnabled": false,
  "browserColorDepth": "16",
  "browserScreenHeight": 18,
  "browserScreenWidth": 22
}
```

