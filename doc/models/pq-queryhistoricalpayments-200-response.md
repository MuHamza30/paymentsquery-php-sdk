
# Pq Queryhistoricalpayments 200 Response

## Structure

`PqQueryhistoricalpayments200Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `links` | [`Links3`](../../doc/models/links-3.md) | Required | Self link and next action links.The Next action links are dependent on the lastEvent, refer to 'query for historical payments Response' section for more details. | getLinks(): Links3 | setLinks(Links3 links): void |
| `embedded` | [`Embedded1`](../../doc/models/embedded-1.md) | Required | - | getEmbedded(): Embedded1 | setEmbedded(Embedded1 embedded): void |

## Example (as JSON)

```json
{
  "_links": {
    "self": {
      "href": "href0"
    },
    "payments:cancel": {
      "href": "href6"
    },
    "payments:settle": {
      "href": "href6"
    },
    "payments:partialSettle": {
      "href": "href0"
    }
  },
  "_embedded": {
    "payments": [
      {
        "lastEvent": "lastEvent2",
        "paymentInstrument": {
          "type": "card/networkToken",
          "card": {
            "number": {
              "last4Digits": "last4Digits2"
            },
            "brand": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        },
        "value": {
          "amount": 18,
          "currency": "currency2"
        }
      },
      {
        "lastEvent": "lastEvent2",
        "paymentInstrument": {
          "type": "card/networkToken",
          "card": {
            "number": {
              "last4Digits": "last4Digits2"
            },
            "brand": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        },
        "value": {
          "amount": 18,
          "currency": "currency2"
        }
      }
    ]
  }
}
```

