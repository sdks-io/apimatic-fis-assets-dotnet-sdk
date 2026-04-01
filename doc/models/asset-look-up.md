
# Asset Look Up

Asset Look up model

## Structure

`AssetLookUp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SearchIdentifier` | `string` | Required | Search Identifier<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `1000` |
| `SearchValue` | `string` | Required | Search Value<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `2147483647` |
| `PageNumber` | `int` | Required | Page Number for pagination<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `AsOfDate` | `DateTime?` | Optional | As of Date for filtering results |
| `AssetType` | `string` | Optional | Type of the Asset<br><br>**Constraints**: *Maximum Length*: `1000` |
| `SubAssetType` | `string` | Optional | Subtype of the Asset<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `100` |

## Example (as JSON)

```json
{
  "searchIdentifier": "CUSIP Number",
  "searchValue": "12345ABC",
  "pageNumber": 1,
  "asOfDate": "2025-05-25",
  "assetType": "Facility",
  "subAssetType": "Term Loan"
}
```

