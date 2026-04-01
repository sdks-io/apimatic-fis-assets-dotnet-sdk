
# Asset Request Status

Asset Request Status

## Structure

`AssetRequestStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | Status of the asset request<br><br>**Constraints**: *Maximum Length*: `10` |
| `AssetId` | `int?` | Optional | ID of the associated asset<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `Comments` | `string` | Optional | Comments related to the asset request<br><br>**Constraints**: *Maximum Length*: `1000` |
| `IssuerId` | `int?` | Optional | ID of the issuer<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `RequestId` | `int?` | Optional | ID of the asset request (ignored in XML serialization)<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `Message` | `string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "status": "Pending",
  "assetId": 12345,
  "comments": "This is a test.",
  "issuerId": 123244,
  "requestId": 123244,
  "message": "This is a test"
}
```

