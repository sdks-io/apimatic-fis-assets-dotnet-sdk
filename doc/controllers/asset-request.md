# Asset Request

```csharp
AssetRequestApi assetRequestApi = client.AssetRequestApi;
```

## Class Name

`AssetRequestApi`

## Methods

* [Update Asset Request](../../doc/controllers/asset-request.md#update-asset-request)
* [Create Asset Request](../../doc/controllers/asset-request.md#create-asset-request)
* [Delete Asset Request](../../doc/controllers/asset-request.md#delete-asset-request)
* [Get Asset Request](../../doc/controllers/asset-request.md#get-asset-request)


# Update Asset Request

For an asset request that has successfully posted through the Asset Request API, the user will be able to update any field of the asset request.

```csharp
UpdateAssetRequestAsync(
    Guid uuid,
    Models.AssetUpdateRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `body` | [`AssetUpdateRequest`](../../doc/models/asset-update-request.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssetRequestResult](../../doc/models/asset-request-result.md).

## Example Usage

```csharp
Guid uuid = new Guid("60bd550c-3fea-4465-aa92-457c616e0bc8");
AssetUpdateRequest body = new AssetUpdateRequest
{
    RequestId = 12345,
    IssuerName = "1-800 Contacts",
    FacilityName = "Term Loan A",
    CusIpNumber = "123AB45C",
    LinNumber = "123AB45C",
    LoanXid = "123AB45C",
    GlobalCommitment = 10000000,
    SpreadType = "LIBOR",
    Spread = 0.14,
    MaturityDate = DateTime.Parse("2025-05-22"),
    MarketTradeType = "PRI",
    PrivateFacility = false,
    Comments = "This is a test.",
    Priority = "Normal",
};

try
{
    ApiResponse<AssetRequestResult> result = await assetRequestApi.UpdateAssetRequestAsync(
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


# Create Asset Request

Based on user supplied values a new asset request will be submitted. When successful a request ID will be returned to provide the user with the ability to search for the status or to delete the asset request.

```csharp
CreateAssetRequestAsync(
    Guid uuid,
    Models.AssetRequestInput body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `body` | [`AssetRequestInput`](../../doc/models/asset-request-input.md) | Body, Optional | Asset request input |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssetRequestResult](../../doc/models/asset-request-result.md).

## Example Usage

```csharp
Guid uuid = new Guid("b576d4f6-0deb-4b40-b9dd-16178216cbbd");
AssetRequestInput body = new AssetRequestInput
{
    IssuerName = "1-800 Contacts",
    FacilityName = "Term Loan A",
    CusIpNumber = "123AB45C",
    LinNumber = "123AB45C",
    LoanXid = "123AB45C",
    GlobalCommitment = 10000000,
    SpreadType = "LIBOR",
    Spread = 0.14,
    MaturityDate = DateTime.Parse("2025-05-22"),
    MarketTradeType = "PRI",
    PrivateFacility = false,
    Comments = "This is a test.",
    Priority = "Normal",
};

try
{
    ApiResponse<AssetRequestResult> result = await assetRequestApi.CreateAssetRequestAsync(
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


# Delete Asset Request

The user will have the ability to cancel (delete) a new asset request. The user will be restricted to only those asset requests submitted by their organization.

```csharp
DeleteAssetRequestAsync(
    Guid uuid,
    Models.AssetDeleteRequest body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `body` | [`AssetDeleteRequest`](../../doc/models/asset-delete-request.md) | Body, Optional | asset request for deletion |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssetRequestResult](../../doc/models/asset-request-result.md).

## Example Usage

```csharp
Guid uuid = new Guid("fbf5094c-accf-4fe1-b7da-4ce29a950c7d");
AssetDeleteRequest body = new AssetDeleteRequest
{
    RequestId = 12345,
    Comments = "This is a test.",
};

try
{
    ApiResponse<AssetRequestResult> result = await assetRequestApi.DeleteAssetRequestAsync(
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


# Get Asset Request

For an asset request that has successfully posted, the user will be able to retrieve the current status of that asset. This will allow the user to follow the steps of the asset request process.

```csharp
GetAssetRequestAsync(
    Guid uuid,
    int requestId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `Guid` | Header, Required | Unique request identifier |
| `requestId` | `int` | Template, Required | requestId<br><br>**Constraints**: `>= 1`, `<= 2147483647` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AssetRequestStatus](../../doc/models/asset-request-status.md).

## Example Usage

```csharp
Guid uuid = new Guid("e5a5532d-2479-46d2-bf99-e5f44022d922");
int requestId = 12345;
try
{
    ApiResponse<AssetRequestStatus> result = await assetRequestApi.GetAssetRequestAsync(
        uuid,
        requestId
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

