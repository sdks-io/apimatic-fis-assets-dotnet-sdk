
# Asset Update Request

Update Asset Request

## Structure

`AssetUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RequestId` | `int` | Required | Request ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `IssuerName` | `string` | Optional | Issuer Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `FacilityName` | `string` | Optional | Facility Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `CusIpNumber` | `string` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `LinNumber` | `string` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `LoanXid` | `string` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `GlobalCommitment` | `double?` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 1`, `<= 7.922816251426434E+28` |
| `SpreadType` | `string` | Optional | Spread Type<br><br>**Constraints**: *Maximum Length*: `15` |
| `Spread` | `double?` | Optional | Spread Value<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `MaturityDate` | `DateTime?` | Optional | Maturity Date |
| `MarketTradeType` | `string` | Optional | Market Trade Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `PrivateFacility` | `bool?` | Optional | Private Facility Indicator |
| `Comments` | `string` | Optional | Additional Comments<br><br>**Constraints**: *Maximum Length*: `1000` |
| `Priority` | `string` | Optional | Priority Level<br><br>**Constraints**: *Maximum Length*: `10` |

## Example (as JSON)

```json
{
  "requestId": 12345,
  "issuerName": "1-800 Contacts",
  "facilityName": "Term Loan A",
  "cusIpNumber": "123AB45C",
  "linNumber": "123AB45C",
  "loanXid": "123AB45C",
  "globalCommitment": 10000000,
  "spreadType": "LIBOR",
  "spread": 0.14,
  "maturityDate": "2025-05-22",
  "marketTradeType": "PRI",
  "privateFacility": false,
  "comments": "This is a test.",
  "priority": "Normal"
}
```

