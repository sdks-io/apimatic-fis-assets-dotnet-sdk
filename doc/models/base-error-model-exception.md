
# Base Error Model Exception

Base Error Model

*This model accepts additional fields of type object.*

## Structure

`BaseErrorModelException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Type<br><br>**Constraints**: *Maximum Length*: `100` |
| `Title` | `string` | Optional | Title<br><br>**Constraints**: *Maximum Length*: `100` |
| `Details` | [`List<ValidationErrorModel>`](../../doc/models/validation-error-model.md) | Optional | Details<br><br>**Constraints**: *Maximum Items*: `200` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "urn:fisglobal:api:error",
  "title": "Unprocessable request",
  "details": [
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    },
    {
      "code": 208,
      "field": "field4",
      "message": "message0"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

