
# Asset Look Up Result

Asset Lookup Result

## Structure

`AssetLookUpResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalCount` | `int?` | Optional | Total count of assets available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `ItemsPerPage` | `int?` | Optional | Number of items displayed per page.<br><br>**Constraints**: `>= 0`, `<= 100` |
| `TotalPages` | `int?` | Optional | Total number of pages available.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `PageNumber` | `int?` | Optional | Current page number.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `CountOnPage` | `int?` | Optional | Number of assets on the current page.<br><br>**Constraints**: `>= 0`, `<= 2147483647` |
| `Assets` | [`List<Asset>`](../../doc/models/asset.md) | Optional | Asset list<br><br>**Constraints**: *Maximum Items*: `100` |
| `Message` | `string` | Optional | Message<br><br>**Constraints**: *Maximum Length*: `255` |

## Example (as JSON)

```json
{
  "totalCount": 100,
  "itemsPerPage": 30,
  "totalPages": 300,
  "pageNumber": 1,
  "countOnPage": 30,
  "message": "This is a test"
}
```

