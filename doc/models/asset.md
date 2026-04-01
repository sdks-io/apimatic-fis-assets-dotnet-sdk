
# Asset

Asset

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AssetId` | `int?` | Optional | Asset ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `IssuerBorrowerId` | `int?` | Optional | Issuer Borrower ID<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `IssuerBorrowerName` | `string` | Optional | Issuer Borrower Name<br><br>**Constraints**: *Maximum Length*: `120` |
| `IssuerCusip` | `string` | Optional | Issuer Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `IssuerBloombergTicker` | `string` | Optional | Issuer Bloomberg Ticker<br><br>**Constraints**: *Maximum Length*: `24` |
| `AssetType` | `string` | Optional | Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `SubAssetType` | `string` | Optional | Sub Asset Type<br><br>**Constraints**: *Maximum Length*: `1000` |
| `AssetName` | `string` | Optional | Asset Name<br><br>**Constraints**: *Maximum Length*: `100` |
| `Cusip` | `string` | Optional | Committee on Uniform Securities Identification Procedures (CUSIP) Number - unique nine-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `9` |
| `Isin` | `string` | Optional | International Securities Identification Number (ISIN) - unique twelve-character alphanumeric identifier of stock or bond<br><br>**Constraints**: *Maximum Length*: `12` |
| `Lin` | `string` | Optional | Loan Identification Number<br><br>**Constraints**: *Maximum Length*: `13` |
| `LoanXId` | `string` | Optional | LoanX ID - Unique identifier of syndicated loan<br><br>**Constraints**: *Maximum Length*: `8` |
| `BloombergId` | `string` | Optional | Bloomberg ID<br><br>**Constraints**: *Maximum Length*: `100` |
| `SedolId` | `string` | Optional | Stock Exchange Daily Official List (SEDOL) ID - seven-character ID code assigned to securities listed on the London Stock Exchange and other UK exchanges<br><br>**Constraints**: *Maximum Length*: `100` |
| `SecurityLevel` | `string` | Optional | Security Level<br><br>**Constraints**: *Maximum Length*: `4` |
| `SecurityLevelDescription` | `string` | Optional | Security Level Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `LienType` | `string` | Optional | Lien Type<br><br>**Constraints**: *Maximum Length*: `4` |
| `LienTypeDescription` | `string` | Optional | Lien Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `CouponType` | `string` | Optional | Coupon Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `CouponTypeDescription` | `string` | Optional | Coupon Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `InterestRateType` | `string` | Optional | Interest Rate Type<br><br>**Constraints**: *Maximum Length*: `1` |
| `InterestRateTypeDescription` | `string` | Optional | Interest Rate Type Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `CouponIndex` | `string` | Optional | Coupon Index<br><br>**Constraints**: *Maximum Length*: `2` |
| `CouponIndexDescription` | `string` | Optional | Coupon Index Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `EffectiveDate` | `DateTime?` | Optional | Effective Date |
| `IssueDate` | `DateTime?` | Optional | Issue Date |
| `LiborSpread` | `double?` | Optional | London Interbank Offered Rate (LIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `PrimeSpread` | `double?` | Optional | Prime Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `EurIborSpread` | `double?` | Optional | Euro Interbank Offered Rate (EURIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `StiborSpread` | `double?` | Optional | Stockholm Interbank Offered Rate (STIBOR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `FedFundsSpread` | `double?` | Optional | Federal Funds Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SofrSpread` | `double?` | Optional | Secured Overnight Financing Rate (SOFR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SonaSpread` | `double?` | Optional | Sterling Overnight Index Average (SONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `EstrSpread` | `double?` | Optional | Euro Short-Term Rate (ESTR) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `TonaSpread` | `double?` | Optional | Tokyo Overnight Average (TONA) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SarnSpread` | `double?` | Optional | Swiss Average Rate Overnight (SARN) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `BsbySpread` | `double?` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Spread<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `LiborFloor` | `double?` | Optional | London Interbank Offered Rate (LIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `PrimeFloor` | `double?` | Optional | Prime Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `EurIborFloor` | `double?` | Optional | Euro Interbank Offered Rate (EURIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `StiborFloor` | `double?` | Optional | Stockholm Interbank Offered Rate (STIBOR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `FedFundsFloor` | `double?` | Optional | Federal Funds Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SofrFloor` | `double?` | Optional | Secured Overnight Financing Rate (SOFR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SonaFloor` | `double?` | Optional | Sterling Overnight Index Average (SONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `EstrFloor` | `double?` | Optional | Euro Short-Term Rate (ESTR) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `TonaFloor` | `double?` | Optional | Tokyo Overnight Average (TONA) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SarnFloor` | `double?` | Optional | Swiss Average Rate Overnight (SARN) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `BsbyFloor` | `double?` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Floor<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SofrCurrentSpreadAdjustment` | `double?` | Optional | Secured Overnight Financing Rate (SOFR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SonaCurrentSpreadAdjustment` | `double?` | Optional | Sterling Overnight Index Average (SONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `EstrCurrentSpreadAdjustment` | `double?` | Optional | Euro Short-Term Rate (ESTR) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `TonaCurrentSpreadAdjustment` | `double?` | Optional | Tokyo Overnight Average (TONA) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `SarnCurrentSpreadAdjustment` | `double?` | Optional | Swiss Average Rate Overnight (SARN) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `BsbyCurrentSpreadAdjustment` | `double?` | Optional | Bloomberg Short-Term Bank Yield Index (BSBY) Current Spread Adjustment<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `CurrentCoupon` | `double?` | Optional | Current Coupon<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `OriginalCommitmentAmount` | `double?` | Optional | Original Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `GlobalCommitmentAmount` | `double?` | Optional | Global Commitment Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `GlobalFundedAmount` | `double?` | Optional | Global Funded Amount<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `IssuePrice` | `double?` | Optional | Issue Price<br><br>**Constraints**: `>= 0`, `<= 7.922816251426434E+28` |
| `Currency` | `string` | Optional | Currency<br><br>**Constraints**: *Maximum Length*: `4` |
| `MaturityDate` | `DateTime?` | Optional | Maturity Date |
| `AssetStatus` | `string` | Optional | Asset Status<br><br>**Constraints**: *Maximum Length*: `100` |
| `AssetStatusCode` | `string` | Optional | Asset Status Code<br><br>**Constraints**: *Maximum Length*: `4` |
| `CountryCode` | `string` | Optional | Country Code<br><br>**Constraints**: *Maximum Length*: `3` |
| `CountryName` | `string` | Optional | Country Name<br><br>**Constraints**: *Maximum Length*: `60` |
| `FirstPaymentDate` | `DateTime?` | Optional | First Payment Date |
| `InterestAccrualBeginDate` | `DateTime?` | Optional | Interest Accrual Begin Date |
| `InterestAccrualMethod` | `string` | Optional | Interest Accrual Method<br><br>**Constraints**: *Maximum Length*: `4` |
| `InterestAccrualMethodDescription` | `string` | Optional | Interest Accrual Method Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `InterestPaymentPeriod` | `string` | Optional | Interest Payment Period<br><br>**Constraints**: *Maximum Length*: `4` |
| `InterestPaymentPeriodDescription` | `string` | Optional | Interest Payment Period Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `PikAccrualRate` | `double?` | Optional | Payment In Kind (PIK) Accrual Rate<br><br>**Constraints**: `>= 0`, `<= 1000` |
| `BusinessDayRule` | `string` | Optional | Business Day Rule<br><br>**Constraints**: *Maximum Length*: `4` |
| `BusinessDayRuleDescription` | `string` | Optional | Business Day Rule Description<br><br>**Constraints**: *Maximum Length*: `100` |
| `IsDefaulted` | `bool?` | Optional | Is Defaulted |
| `DefaultDate` | `DateTime?` | Optional | Default Date |
| `IsCovenantLite` | `bool?` | Optional | Is Covenant Lite |
| `Is144A` | `bool?` | Optional | Is 144A |
| `IsEomPaying` | `bool?` | Optional | Is End Of Month Paying |

## Example (as JSON)

```json
{
  "assetId": 12345,
  "issuerBorrowerId": 12345,
  "issuerBorrowerName": "Dynegy Holdings Inc",
  "issuerCusip": "12345ABC",
  "issuerBloombergTicker": "AAABBB",
  "assetType": "Facility",
  "subAssetType": "Term Loan",
  "assetName": "Term Loan",
  "isin": "ABC1234EFG^",
  "lin": "ABC1234EFG^",
  "bloombergId": "ABC1234EFG^",
  "sedolId": "ABC1234EFG^",
  "securityLevel": "ABCD",
  "securityLevelDescription": "ABC1234EFG^",
  "lienTypeDescription": "First Lien",
  "couponType": "F",
  "couponTypeDescription": "Fixed",
  "interestRateType": "V",
  "interestRateTypeDescription": "Floating",
  "couponIndex": "PR",
  "couponIndexDescription": "Prime^",
  "effectiveDate": "2025-05-22",
  "issueDate": "2025-05-22",
  "liborSpread": 0.14,
  "primeSpread": 0.14,
  "eurIBORSpread": 0.14,
  "stiborSpread": 0.14,
  "fedFundsSpread": 0.14,
  "sofrSpread": 0.14,
  "sonaSpread": 0.14,
  "estrSpread": 0.14,
  "tonaSpread": 0.14,
  "sarnSpread": 0.14,
  "bsbySpread": 0.14,
  "liborFloor": 0.14,
  "primeFloor": 0.14,
  "eurIborFloor": 0.14,
  "stiborFloor": 0.14,
  "fedFundsFloor": 0.14,
  "sofrFloor": 0.14,
  "sonaFloor": 0.14,
  "estrFloor": 0.14,
  "tonaFloor": 0.14,
  "sarnFloor": 0.14,
  "bsbyFloor": 0.14,
  "sofrCurrentSpreadAdjustment": 0.14,
  "sonaCurrentSpreadAdjustment": 0.14,
  "estrCurrentSpreadAdjustment": 0.14,
  "tonaCurrentSpreadAdjustment": 0.14,
  "sarnCurrentSpreadAdjustment": 0.14,
  "bsbyCurrentSpreadAdjustment": 0.14,
  "currentCoupon": 0.14,
  "originalCommitmentAmount": 0.14,
  "globalCommitmentAmount": 0.14,
  "globalFundedAmount": 0.14,
  "issuePrice": 0.14,
  "currency": "USD",
  "maturityDate": "2025-05-22",
  "assetStatus": "Actively Maintained",
  "assetStatusCode": "A",
  "countryCode": "USA",
  "countryName": "United States of America",
  "firstPaymentDate": "2025-05-22",
  "interestAccrualBeginDate": "2025-05-22",
  "interestAccrualMethod": "A0",
  "interestAccrualMethodDescription": "Actual/360",
  "interestPaymentPeriod": "M001",
  "interestPaymentPeriodDescription": "1 Month",
  "pikAccrualRate": 0.14,
  "businessDayRule": "NBD",
  "businessDayRuleDescription": "Next Business Day",
  "isDefaulted": false,
  "defaultDate": "2025-05-22",
  "isCovenantLite": false,
  "is144A": false,
  "isEOMPaying": false
}
```

