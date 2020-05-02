# Supported Protocols and APIs

This guide explains how Loginbuddy supports inbound and outbound traffic.

All together, these specifications are referenced:

- [OAuth 2.0](https://tools.ietf.org/html/rfc6749)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)
- [OAuth 2.0 Pushed Authorization Requests](https://tools.ietf.org/html/draft-ietf-oauth-par-01)

Loginbuddy also provides internal management APIs. These are explained further down.

## Message flows

- **inbound:** response_type=code, grant_type=authorization_code, optionally with PKCE
- **outbound:** response_type=code, response_type=id_token, grant_type=authorization_code, by default with PKCE

## Endpoints (inbound, client to Loginbuddy)

**Notes:**

- any parameter can be provided once only. If a parameter is provided multiple times Loginbuddy will fail the request!
- only *response_type=code* and *grant_type=authorization_code* are supported
- if Loginbuddy is deployed as a sidecar the inbound section is different, it does not use OAuth. Please refer to the **Configuration** guide

### /authorize

This endpoint can be used with *GET* or *POST*.

Legend:

- X: required
- O: optional

|Parameter    |Usage  |Comment|
|-------------|-------|-------|
|client_id    | X     |MUST be one of the values registered in *config.json*|
|response_type| X     |MUST be 'code'. Other response types may be supported in the future|
|redirect_uri | O     |Required for public clients and if multiple redirect_uri's have been registered for this client. Optional otherwise|
|scope        | O     |Required for public clients. MUST match at least one value as configured in *discovery.json*|   
|nonce        | O     |Will be forwarded to the selected provider. If omitted, Loginbuddy will create one|
|prompt       | O     |will be forwarded to the selected provider|
|login_hint   | O     |will be forwarded to the selected provider|
|id_token_hint| O     |will be forwarded to the selected provider|
|state        | O     |Used only between the client and Loginbuddy. Will be attached to any response to the client's redirect_uri|
||||
|code_challenge| O     |Supported for [PKCE](https://tools.ietf.org/html/rfc7636)|
|code_challenge_method| O |Required if 'code_challenge' is used. Only 'S256' is supported|
||||
|provider| O     |If provided it MUST match one of the values registered in *config.json*. Loginbuddy redirects to that given provider directly, otherwise users will be prompted to select one|
|obfuscate_token | O |If set to *true* Loginbuddy will not return the provider issued access_token and refresh_token to the requesting client. Instead it will set fake values|

### /pauthorize

This endpoint can be used with *POST*. It supports OAuth Pushed Authorization Requests. At this time (March 2020) it is in an early stage but promising and therefore being supported.
The incoming request may be created as for **/authorize** but only with POST as a backend call. The response includes this message:

```
{
    "request_uri": "urn:example:bwc4JK-ESC0w8acc191e-Y1LTC2",
    "expires_in": 90
}
```

The requesting client should use the given **request_uri** to call **GET /authorize?request_uri={given_value}**. The response will be as expected from a default authorization request.

### /token

This endpoint can be used with *POST* and *content-type=application/x-www-form-urlencoded*.

Legend:
- X: required
- O: optional

|Parameter    |Usage  |Comment|
|-------------|-------|-------|
|client_id    | X     |MUST be one of the values registered in *config.json*|
|client_secret| O     |Required for confidential clients|
|grant_type   | X     |MUST be 'authorization_code'. Other grant types may be supported in the future|
|code         | X     |MUST be the value issued to the client as a result of the authorization_code request|
|redirect_uri | O     |Required if a value was provided at the initial authorization_request. In that case it MUST also match the original value|
||||
|code_verifier| O     |Required if a 'code_challenge' was provided at the original authorization_code request|

**Note:**
- Instead of using parameters *client_id, client_secret* the values can also be provided as HTTP header:
  - Authorization Basic base64(client_id:client_secret)
  
#### Token response

Loginbuddy conveyes the providers token response as-is to the client. However, Loginbuddy adds content:

- *details_provider*: the id_token payload (if the id_token validation was successful), the userinfo payload, the chosen provider  
- *details_loginbuddy:* specifics about the Loginbuddy instance such as the *issuer*'
- *details_normalized:* in cases where providers do not provide OpenID Connect compliant claims, a normalized version can be found here

More details on responses can be found in the *Configuration* document.

### /discovery

This endpoint can be used with *GET* and does not require any incoming parameters.

The response is of *content-type=application/json* and contains the configured discovery document (*discovery.json*)

### /userinfo

Loginbuddy exposes this endpoint to forward the request to the OpenID Provider that has issued the used access_token
  - the feature is only active for a configured time

### /jwks_uri

This endpoint can be used with *GET*.

Loginbuddy exposes this endpoint to be used if Loginbuddy created a response as a signed JWT
  - to receive a signed JWT configured **"signed_response_alg": "RS256"** for the desired client in **config.json** 

## Endpoints (outbound, Loginbuddy to OpenID Provider)

### /authorize

Loginbuddy uses the same parameters, always:

Legend:
- X: required
- O: optional

|Parameter     |Usage  |Comment|
|--------------|-------|-------|
|client_id     | X     |As configured in *config.json* for the selected provider|
|redirect_uri  | X     |As configured in *config.json* for the selected provider|
|scope         | X     |As configured in *config.json* for the selected provider. 'openid email profile' if left empty|   
|response_type | X     |As configured in **config.json**, 'code' or 'id_token'|
|nonce         | X     |Used from the incoming clients request. A generated value otherwise|
|prompt        | O     |As given by the client. Empty otherwise|
|response_mode | O     |As configured in **config.json**. Skipped if not configured|
|login_hint    | O     |As given by the client. Empty otherwise|
|id_token_hint | O     |As given by the client. Empty otherwise|
|state         | X     |Generated per authorization request|
|code_challenge| X     |Generated per authorization request. Can be disabled using 'pkce=false' in **config.json**|
|code_challenge_method | X |'S256'|

### /token

Legend:
- X: required
- O: optional

|Parameter    |Usage  |Comment|
|-------------|-------|-------|
|client_id    | X     |As configured in *config.json* for the selected provider|
|client_secret| X     |As configured in *config.json* for the selected provider|
|grant_type   | X     |'authorization_code'|
|code         | X     |As given by the provider|
|redirect_uri | X     |As configured in *config.json* for the selected provider|
|code_verifier| X     |Required if a 'code_challenge' was provided at the original authorization_code request|

### /jwks_uri

- Loginbuddy downloads the JSON Web Keys in order to validate issued id_token. Loginbuddy will send a request only if an id_token has been issued.
- Loginbuddy does not accept id_token that were signed with *alg=none*.
- For Self-Issued OpenID Providers Loginbuddy used the JWK that is included in the issued id_token

### /userinfo

Loginbuddy uses an issued access_token to retrieve the response of the providers /userinfo endpoint. This will be part of 
Loginbuddys response to the requesting client.

### /registration

If Loginbuddy is configured to support OpenID Connect Dynamic Registration it will register itself after requesting the OpenID Configuration document.

For the registration Loginbuddy creates a JSON document that includes:

- **redirect_uris**: a JSON array with one endpoint (ending in */callback*)
- **token_endpoint_auth_method**: *client_secret_post*

## Management Endpoints (inbound)

**NOTE:** at this time only GET is supported

Loginbuddy is an ephemeral container having the idea to launch a new container to apply updated configurations. Nevertheless, for longer running instances 
a management API is provided that allows updates at runtime.

All management APIs are OAuth protected and need a valid access_token!

### /management/token

This endpoint issues access_token that can be used to access the configuration endpoints. This endpoint supports *POST*.

In order to retrieve an access_token a client needs to be registered in *config.json* first:

```
{
    "client_id": "configure-me",  // specify your client_id
    "client_secret": "configure-me",  // specify your client_secret
    "client_type": "confidential",  // the client has to be confidential
    "client_uri": "https://local.loginbuddy.net", // not used but required. Update the domain only
    "redirect_uri": "https://local.loginbuddy.net/management/callback", // not used but required. Update the domain only
    "providers": ["loginbuddy"] // 'loginbuddy' MUST be configured as the one and only provider. A provider configuration itself is not required
}
```

This client can now request a token using the OAuth client_credentials flow:

```
Method:POST
Path: /management/token
Headers:
  Authorization: Basic base64(client_id:client_secret)  // practically a basic authorization header 
  Content-Type: application/x-www-form-urlencoded
Body:
scope={loginbuddy-scopes}&resource=https://{domain-loginbuddy}/management/configuration&grant_type=client_credentials&nonce={nonce-is-an-optional-value}
```
**Notes**:
- 'scope' is a space-separated list of values. Valid values are listed further down. This parameter is required
- 'authorization': body parameters 'client_id' and 'client_secret' may be used *instead* of the authorization header

The response is a default OAuth 2.0 response:

```
{
  "access_token":"a-jwt-based-access-token",
  "token_type":"Bearer",
  "expires_in":"300",  // this is a lifetime of 5 minutes
  "scope":"list-of-granted-scopes",
}
```

The access_token contains these claims:

```
{
  "iss": "https://local.loginbuddy.net",
  "sub": "clientIdForTestingLoginbuddyManagement",
  "aud": "https://local.loginbuddy.net",
  "exp": 1588394909,
  "iat": 1588394609,
  "jti": "FWc5J1m0Sqev-8IH0m1lWQ",
  "nbf": 1588394489,
  "resource": "https://local.loginbuddy.net/management/configuration",
  "scope": "management.configuration.read.clients management.configuration.read.providers management.configuration.read.discovery management.configuration.read.properties"
}
```

### /management/configuration/{type}

This endpoint can be used with *GET*. All requests require a valid access_token specified in the authorization header:

`Authorization: Bearer {access_token}`

The used token must have been granted for the required scope and for the resource *.../management/configuration*.

Legend:
- X: required
- O: optional

|URL path parameter|Usage  |Comment|
|------------------|-------|-------|
|type              | X     |indicates the type of configuration. Valid values are: clients, providers, discovery, properties|
|client_id         | X     |a client_id as configured in *config.json*. The details of this client will be returned as JSON document|
|provider          | X     |a provider as configured in *config.json*. The details of this provider will be returned as JSON document|

Examples:
- `GET /management/configuration/{type}/{client_id}`
    - `GET /management/configuration/client/myClientId`
- `GET /management/configuration/{type}/{provider}`
    - `GET /management/configuration/providers/server_loginbuddy`
- `GET /management/configuration/discovery`
- `GET /management/configuration/properties`

### Loginbuddy scopes

To handle management requests Loginbuddy now supports its own scope values. Scopes are hierarchical and therefore support very broad but also very narrow use cases in regards to the management tasks.

These first scopes were created to support the configuration endpoints and therefore they are pretty straight forward:

|SCOPE|Description|Note|
|-----|-----------|----|
|management|access to any management APIs||
|management.configuration|access to configuration management APIs||
|management.configuration.read|access to any read-only configuration APIs||
|management.configuration.read.clients|access to read-only client configuration APIs||
|management.configuration.read.providers|access to read-only providers configuration APIs||
|management.configuration.read.properties|access to read-only properties configuration APIs||
|management.configuration.read.discovery|access to read-only discovery configuration APIs||
|management.configuration.write|access to any write-only configuration APIs|Currently not supported|
|management.configuration.write.clients|access to write-only client configuration APIs|Currently not supported|
|management.configuration.write.providers|access to write-only providers configuration APIs|Currently not supported|
|management.configuration.write.properties|access to write-only properties configuration APIs|Currently not supported|
|management.configuration.write.discovery|access to write-only discovery configuration APIs|Currently not supported|

Examples:

- `scope=management`  // a client having granted this scope can execute any supported management operation
- `scope=management.configuration.read`  // a client having granted this scope can execute any configuration read operation
- `scope=management.configuration.write.clients`  // a client having granted this scope can only execute write operation of clients 
- `scope=management.configuration.write scope=management.configuration.read`  // a client having granted these scopes can execute any read and write operation 