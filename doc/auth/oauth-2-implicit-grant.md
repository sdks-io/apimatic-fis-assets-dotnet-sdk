
# OAuth 2 Implicit Grant



Documentation for accessing and setting credentials for default.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| OauthClientId | `string` | OAuth 2 Client ID | `OauthClientId` | `OauthClientId` |
| OauthRedirectUri | `string` | OAuth 2 Redirection endpoint or Callback Uri | `OauthRedirectUri` | `OauthRedirectUri` |
| OauthToken | `Models.OauthToken` | Object for storing information about the OAuth token | `OauthToken` | `OauthToken` |



**Note:** Auth credentials can be set using `DefaultCredentials` in the client builder and accessed through `DefaultCredentials` method in the client instance.

## Usage Example



Your application must obtain user authorization before it can execute an endpoint call in case this SDK chooses to use *OAuth 2.0 Implicit Grant* to obtain a user's consent to perform an API request on user's behalf. This authorization includes the following steps

This process requires the presence of a client-side JavaScript code on the redirect URI page to receive the *access token* after the consent step is completed.

### 1\. Obtain user consent

To obtain user's consent, you must redirect the user to the authorization page. The `BuildAuthorizationUrl()` method creates the URL to the authorization page.

```csharp
string authUrl = await client.DefaultCredentials.BuildAuthorizationUrl();
```

### 2\. Handle the OAuth server response

Once the user responds to the consent request, the OAuth 2.0 server responds to your application's access request by redirecting the user to the redirect URI specified set in `Configuration`.

The redirect URI will receive the *access token* as the `token` argument in the URL fragment.

```
https://example.com/oauth/callback#token=XXXXXXXXXXXXXXXXXXXXXXXXX
```

The access token must be extracted by the client-side JavaScript code. The access token can be used to authorize any further endpoint calls by the JavaScript code.


