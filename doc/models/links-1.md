
# Links 1

links to the pages.

## Structure

`Links1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `self` | [`Self2`](../../doc/models/self-2.md) | Required | Self link to the page. | getSelf(): Self2 | setSelf(Self2 self): void |
| `next` | [`?Next`](../../doc/models/next.md) | Optional | Next page link if the response contains more pages. | getNext(): ?Next | setNext(?Next next): void |

## Example (as JSON)

```json
{
  "self": {
    "href": "href0"
  },
  "next": {
    "href": "href4"
  }
}
```

