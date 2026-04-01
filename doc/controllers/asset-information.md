# Asset Information

```csharp
AssetInformationApi assetInformationApi = client.AssetInformationApi;
```

## Class Name

`AssetInformationApi`

## Methods

* [Search Identifiers](../../doc/controllers/asset-information.md#search-identifiers)
* [Get Code List](../../doc/controllers/asset-information.md#get-code-list)
* [Get Assets Lookup](../../doc/controllers/asset-information.md#get-assets-lookup)
* [Get Assets](../../doc/controllers/asset-information.md#get-assets)


# Search Identifiers

There is a maximum of 5 values that will be returned to the user. These are the available Search Identifiers used in the lookup API.

```csharp
SearchIdentifiersAsync(
    Guid uuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SearchIdentifiers](../../doc/models/search-identifiers.md).

## Example Usage

```csharp
Guid uuid = new Guid("f6c7f7cc-a3d5-47dd-8788-7aa522a3cce1");
try
{
    ApiResponse<SearchIdentifiers> result = await assetInformationApi.SearchIdentifiersAsync(uuid);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BaseErrorModelException)
    {
       // TODO: Handle BaseErrorModelException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Code List

Returns all results for the code type (i.e. country) entered. The results include codes and descriptions for the entered code type.

```csharp
GetCodeListAsync(
    Guid uuid,
    string codeType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `codeType` | `string` | Template, Required | Code Type<br><br>**Constraints**: *Maximum Length*: `25` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CodeAssetTypeList](../../doc/models/code-asset-type-list.md).

## Example Usage

```csharp
Guid uuid = new Guid("b927d2df-32c2-4ff6-b95d-403258e438a3");
string codeType = "ASSET_TYPE";
try
{
    ApiResponse<CodeAssetTypeList> result = await assetInformationApi.GetCodeListAsync(
        uuid,
        codeType
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BaseErrorModelException)
    {
       // TODO: Handle BaseErrorModelException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets Lookup

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search across multiple search identifiers(retrieved from the GET Search Identifiers API), with multiple asset ids.

```csharp
GetAssetsLookupAsync(
    Guid uuid,
    Models.AssetLookUp body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `body` | [`AssetLookUp`](../../doc/models/asset-look-up.md) | Body, Optional | input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssetLookUpResult](../../doc/models/asset-look-up-result.md).

## Example Usage

```csharp
Guid uuid = new Guid("73a20683-03f2-4425-8093-d757101d1746");
AssetLookUp body = new AssetLookUp
{
    SearchIdentifier = "CUSIP Number",
    SearchValue = "12345ABC",
    PageNumber = 1,
    AsOfDate = DateTime.Parse("2025-05-25"),
    AssetType = "Facility",
    SubAssetType = "Term Loan",
};

try
{
    ApiResponse<AssetLookUpResult> result = await assetInformationApi.GetAssetsLookupAsync(
        uuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BaseErrorModelException)
    {
       // TODO: Handle BaseErrorModelException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |


# Get Assets

Provides the user with a detailed listing of values associated with each asset included in the search string. The user will be able to search multiple assets using their Asset ID.

```csharp
GetAssetsAsync(
    Guid uuid,
    string assetIds)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `assetIds` | `string` | Query, Required | semicolon separated asset id list<br><br>**Constraints**: *Maximum Length*: `2000` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Assets](../../doc/models/assets.md).

## Example Usage

```csharp
Guid uuid = new Guid("2603dd4d-d3ea-400c-842c-71288cc2c412");
string assetIds = "12345;67890";
try
{
    ApiResponse<Assets> result = await assetInformationApi.GetAssetsAsync(
        uuid,
        assetIds
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is BaseErrorModelException)
    {
       // TODO: Handle BaseErrorModelException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 401 | Unauthorized | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 422 | Unprocessable Content | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |
| 500 | Internal Server Error | [`BaseErrorModelException`](../../doc/models/base-error-model-exception.md) |

