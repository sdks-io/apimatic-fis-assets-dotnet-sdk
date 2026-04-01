
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerCredentials | [`BearerCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| DefaultCredentials | [`DefaultCredentials`](auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

The API client can be initialized as follows:

## Code-Based Initialization

```csharp
using AssetMasterServicesAssets.Standard;
using AssetMasterServicesAssets.Standard.Authentication;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

AssetMasterServicesAssetsClient client = new AssetMasterServicesAssetsClient.Builder()
    .BearerCredentials(
        new BearerModel.Builder(
            "Authorization"
        )
        .Build())
    .DefaultCredentials(
        new DefaultModel.Builder(
            "OAuthClientId",
            "OAuthRedirectUri"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(AssetMasterServicesAssets.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

## Configuration-Based Initialization

```csharp
using AssetMasterServicesAssets.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = AssetMasterServicesAssetsClient
    .FromConfiguration(configuration.GetSection("AssetMasterServicesAssets"));
```

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## AssetMasterServices-AssetsClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AssetInformationApi | Gets AssetInformationApi. |
| AssetRequestApi | Gets AssetRequestApi. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| BearerCredentials | Gets the credentials to use with Bearer. | [`IBearerCredentials`](auth/custom-header-signature.md) |
| DefaultCredentials | Gets the credentials to use with Default. | [`IDefaultCredentials`](auth/oauth-2-implicit-grant.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the AssetMasterServices-AssetsClient using the values provided for the builder. | `Builder` |

## AssetMasterServices-AssetsClient Builder Class

Class to build instances of AssetMasterServices-AssetsClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `BearerCredentials(Action<BearerModel.Builder> action)` | Sets credentials for Bearer. | `Builder` |
| `DefaultCredentials(Action<DefaultModel.Builder> action)` | Sets credentials for Default. | `Builder` |

