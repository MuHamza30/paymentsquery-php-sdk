
# Device Data Required Response

## Structure

`DeviceDataRequiredResponse`

## Inherits From

[`PaymentsResponse202`](../../doc/models/payments-response-202.md)

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `deviceDataCollection` | [`?DeviceDataCollection`](../../doc/models/device-data-collection.md) | Optional | - | getDeviceDataCollection(): ?DeviceDataCollection | setDeviceDataCollection(?DeviceDataCollection deviceDataCollection): void |
| `actions` | [`?DeviceDataRequiredActionList`](../../doc/models/device-data-required-action-list.md) | Optional | - | getActions(): ?DeviceDataRequiredActionList | setActions(?DeviceDataRequiredActionList actions): void |

## Example (as JSON)

```json
{
  "outcome": "3dsDeviceDataRequired",
  "transactionReference": "transactionReference0",
  "deviceDataCollection": {
    "jwt": "jwt6",
    "url": "url0",
    "bin": "bin6"
  },
  "_actions": {
    "supply3dsDeviceData": {
      "href": "href8",
      "method": "method0"
    }
  }
}
```

