
# Custom Header Signature



Documentation for accessing and setting credentials for Bearer.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `string` | Please insert JWT with Bearer into field | `Authorization` | `Authorization` |



**Note:** Auth credentials can be set using `BearerCredentials` in the client builder and accessed through `BearerCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using AssetMasterServicesAssets.Standard;
using AssetMasterServicesAssets.Standard.Authentication;

namespace ConsoleApp;

AssetMasterServicesAssetsClient client = new AssetMasterServicesAssetsClient.Builder()
    .BearerCredentials(
        new BearerModel.Builder(
            "Authorization"
        )
        .Build())
    .Build();
```


