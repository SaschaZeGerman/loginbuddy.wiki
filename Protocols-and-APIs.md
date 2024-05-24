# Supported Protocols and APIs

This guide explains how Loginbuddy supports inbound and outbound traffic.

All together, these specifications are referenced:

- [OAuth 2.0](https://tools.ietf.org/html/rfc6749)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)
- [OAuth 2.0 Pushed Authorization Requests](https://datatracker.ietf.org/doc/html/rfc9126)
- [Proof Key for Code Exchange by OAuth Public Clients (PKCE)](https://tools.ietf.org/html/rfc7636)
- [Demonstration of Proof of Possession](https://tools.ietf.org/html/rfc9449)
- [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396)

Loginbuddy also provides internal management APIs. These are explained further down.

Loginbuddy supports OAuth 2.0 authorization_code and refresh_token flows for incoming requests. It uses *response_type=code* or *response_type=id_token* or *grant_type=refresh_token* when communicating with OpenID Connect providers.

The token response that Loginbuddy produces contains the original response of the selected provider. In most cases it should match the specification as found in RFC 6749 (OAuth 2.0). 
However, Loginbuddy adds more claims that represent one of its benefits. Here is a typical response as produced by an OAuth/ OpenID Connect provider: 

    {"access_token":"...", "refresh_token": "...", "id_token":"...", "scope":"...", "token_type":"Bearer", "expires_in": 3600}
    
As an added value, Loginbuddy generates these claims (more explanations further down):

    { ... "details_provider": {...}, "details_loginbuddy": {...}, "details_normalized": {...} ... }
    
These added claims allow your application to extract user details without any further validations or API requests. Loginbuddy has done that for you already!    

## Token validation and security

Loginbuddy is made to follow best practices for OAuth and OpenID Connect. For that reason, Loginbuddy always follows this pattern:

### Provider requests (Loginbuddy to provider)

- **response_type=code** or **response_type=id_token**: never using an implicit flow that returns an access_token
- **nonce** and **state**: uses these parameters to manage sessions and to verify id_token
- **PKCE (RFC 7636)**: supports PKCE inbound and outbound
- **TLS/SSL**: only accepts https connections, does not communicate with servers that have self-signed certificates
- **id_token validation**: validates any received id_token (signature, nonce, iss, exp, aud, alg)

### Client authorization request (Client to Loginbuddy)

Your client needs to execute an OAuth authorization request. Loginbuddy acts as an OAuth server and is implemented as such. Loginbuddy supports these parameters:

- **client_id, scope, response_type, code_challenge, code_challenge_method, redirect_uri, state, nonce**
- **id_token_hint, login_hint, prompt, authorization_details** // forwarded to the target provider without further processing
- **provider, obfuscate_token** // Loginbuddy specific

This should give your client great control over the flow.

### Client token exchange (Client to Loginbuddy)

Loginbuddy will issue an authorization_code and expects your client to use it in exchange for the final response. Your client may send these parameters:

- **client_id, client_secret, redirect_uri, grant_type, code_verifier, code**

### Client refresh_token request (Client to Loginbuddy)

Loginbuddy will accept a refresh_token request and forwards it to the provider. This feature only works if the original token was requested with *obfuscate=true*. Your client may send these parameters:

- **client_id, client_secret, grant_type, refresh_token, scope**

## Endpoints (inbound, client to Loginbuddy)

**Notes:**

- any parameter can be provided once only. If a parameter is provided multiple times Loginbuddy will fail the request!
- only *response_type=code*, *grant_type=authorization_code* and *grant_type=refresh_token* are supported
- if Loginbuddy is deployed as a sidecar the inbound section is different, it does not use OAuth. Please refer to the **Configuration** guide

### /authorize

This endpoint can be used with *GET* or *POST* with *content-type=application/x-www-form-urlencoded*.

Legend:

- X: required
- O: optional

| Parameter             |Usage  | Comment                                                                                                                                                                       |
|-----------------------|-------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| client_id             | X     | MUST be one of the values registered in *config.json*                                                                                                                         |
| response_type         | X     | MUST be 'code'. Other response types may be supported in the future                                                                                                           |
| redirect_uri          | O     | Required for public clients and if multiple redirect_uri's have been registered for this client. Optional otherwise                                                           |
| scope                 | O     | Required for public clients. MUST match at least one value as configured in *discovery.json*                                                                                  |   
| nonce                 | O     | Will be forwarded to the selected provider. If omitted, Loginbuddy will create one                                                                                            |
| prompt                | O     | will be forwarded to the selected provider                                                                                                                                    |
| login_hint            | O     | will be forwarded to the selected provider                                                                                                                                    |
| id_token_hint         | O     | will be forwarded to the selected provider                                                                                                                                    |
| authorization_details | O     | will be forwarded to the selected provider                                                                                                                                    |
| state                 | O     | Used only between the client and Loginbuddy. Will be attached to any response to the client's redirect_uri                                                                    |
|                       ||                                                                                                                                                                               |
| code_challenge        | O     | Supported for [PKCE](https://tools.ietf.org/html/rfc7636)                                                                                                                     |
| code_challenge_method | O | Required if 'code_challenge' is used. Only 'S256' is supported                                                                                                                |
|                       ||                                                                                                                                                                               |
| provider              | O     | If provided it MUST match one of the values registered in *config.json*. Loginbuddy redirects to that given provider directly, otherwise users will be prompted to select one |
| obfuscate_token       | O | If set to *true* Loginbuddy will not return the provider issued access_token and refresh_token to the requesting client. Instead it will return encrypted values              |

### /initialize

If the initial authorization request did not include a preferred provider (parameter *provider*) a page is displayed that allows users to choose a provider.
This is where users may choose an unknown provider so that Loginbuddy registers dynamically at that provider.
If the parameter *provider* was given initially, Loginbuddy redirects to this endpoint (302) instead of displaying a HTML form.

In any case, the final response is a redirect (302) to the target provider.

#### User selected a provider:

*POST* /initialize

| Parameter     | Usage | Comment                                                                                                              |
|---------------|-------|----------------------------------------------------------------------------------------------------------------------|
| provider      | X     | The name of the provider (form field 'provider')                                                                     |
| session       | X     | The current session (form field 'session')                                                                           |

If a user chose to add a provider via dynamic registration:

| Parameter     | Usage | Comment                                                                                                              |
|---------------|-------|----------------------------------------------------------------------------------------------------------------------|
| provider      | X     | Set to 'dynamic_provider' if the user configured an 'issuer' for dynamic registration at a target provider           |
| issuer        | X     | The issuer which the user want to use                                                                                |
| discovery_url | O     | Required if an issuer was given whose discovery URL cannot be created with {issuer}/.well-known/openid-configuration |

*Note:* dynamic registrations like this are only supported:
- if the Loginbuddy client was configured with 'accept_dynamic_provider=true'
- if Loginbuddys container 'loginbuddy-oidcdr' is running
- if Loginbuddy was configured with ENV: 'SUPPORT_OIDCDR=true'

For more details see [Configuration](https://github.com/SaschaZeGerman/loginbuddy/wiki/Configuration) and [Deployment](https://github.com/SaschaZeGerman/loginbuddy/wiki/Deployment)

### /pauthorize

This endpoint can be used with *POST*. It supports OAuth Pushed Authorization Requests.
The incoming request may be created as for **/authorize** but only with POST as a back-channel request. The response has this structure:

```
{
    "request_uri": "urn:loginbuddy:bwc4JK-ESC0w8acc191e-Y1LTC2",
    "expires_in": 90
}
```

The requesting client should then use the given **request_uri** and its **client_id** to call **GET /authorize?request_uri={given_value}&client_id={client_id}**. The response will be as expected from a default authorization request.

### /token

This endpoint can be used with *POST* and *content-type=application/x-www-form-urlencoded*.

Legend:
- X: required
- O: optional

**For grant_type=authorization_code**

|Parameter    |Usage  | Comment                                                                                                                  |
|-------------|-------|--------------------------------------------------------------------------------------------------------------------------|
|client_id    | X     | MUST be one of the values registered in *config.json*                                                                    |
|client_secret| O     | Required for confidential clients                                                                                        |
|grant_type   | X     | MUST be 'authorization_code'                        |
|code         | X     | MUST be the value issued to the client as a result of the authorization_code request                                     |
|redirect_uri | O     | Required if a value was provided at the initial authorization_request. In that case it MUST also match the original value |
|||                                                                                                                          |
|code_verifier| O     | Required if a 'code_challenge' was provided at the original authorization_code request                                   |

**For grant_type=refresh_token**

| Parameter     |Usage  | Comment                                                                                                     |
|---------------|-------|-------------------------------------------------------------------------------------------------------------|
| client_id     | X     | MUST be one of the values registered in *config.json*                                                       |
| client_secret | O     | Required for confidential clients                                                                           |
| grant_type    | X     | MUST be 'refresh_token'                                                                                     |
| refresh_token | X     | MUST be the refresh_token issued to the client as a result of and earlier the authorization_code flow       |
| scope         | O     | Optionally specify SCOPE. Most providers will grant the same as granted at earlier requests if not provided |

**Note:**
- Instead of using parameters *client_id, client_secret* the values can also be provided as HTTP header:
  - Authorization: Basic base64encoded(client_id:client_secret)
- grant_typen=refresh_token only works if Loginbuddy was configured to create an obfuscated access_token and refresh_token in an earlier authorization_code flow. This is due to Loginbuddy having to remember for which provider that token was issued originally. That info is stored in the obfuscated (encrypted) refresh_token
  
#### Token response

Loginbuddy conveyes the providers token response as-is to the client. However, Loginbuddy adds content:

- *details_provider*: the id_token payload (if the id_token validation was successful), the userinfo payload, the chosen provider  
- *details_loginbuddy:* specifics about the Loginbuddy instance such as the *issuer*
- *details_normalized:* in cases where providers do not provide OpenID Connect compliant claims, a normalized version can be found here

More details on responses can be found in the *Configuration* document.

### /discovery

This endpoint can be used with *GET* or *POST* and does not require any incoming parameters.

The response is of *content-type=application/json* and contains the configured discovery document (*discovery.json*)

### /userinfo

Loginbuddy exposes this endpoint to forward requests to the OpenID Provider that has issued the used access_token. It can be used with *GET* or *POST*.
  - the feature is only active for a configured time

### /jwks_uri

This endpoint can be used with *GET* or *POST*.

Loginbuddy exposes public keys used to validate signed responses or access_token that were issued for management tasks
  - a signed response is returned for clients that were configured with **signed_response_alg** in **config.json** 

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
|code_challenge| X     |Generated per authorization request. Can be disabled using 'pkce=false' in **config.json** per provider|
|code_challenge_method | X |'S256'|

### /pauthorize (pushed authorization endpoint)

Loginbuddy sends a request to the PAR endpoint and authenticates via **client_secret_post**.

After receiving the response it sends a request to the authorization endpoint including the received **request_uri** and its **client_id**.

If the PAR request fails, for whatever reason, Loginbuddy falls back to an *ordinary* authorization code flow.

Loginbuddy always prefers the PAR endpoint if the provider has it configured. 

### /token

Legend:
- X: required
- O: optional

| Parameter     |Usage  | Comment                                                                                |
|---------------|-------|----------------------------------------------------------------------------------------|
| client_id     | X     | As configured in *config.json* for the selected provider                               |
| client_secret | X     | As configured in *config.json* for the selected provider                               |
| grant_type    | X     | 'authorization_code' or 'refresh_token'                                                |
| code          | X     | As given by the provider                                                               |
| redirect_uri  | X     | As configured in *config.json* for the selected provider                               |
| code_verifier | X     | Required if a 'code_challenge' was provided at the original authorization_code request |
| refresh_token | X     | For rerefresh_token requests                                                           |
| scope         | X     | For rerefresh_token requests  |

### /jwks_uri

- Loginbuddy downloads the JSON Web Keys in order to validate issued id_token. Loginbuddy will send a request only if an id_token has been issued.
- Loginbuddy does not accept id_token that were signed with *alg=none*.
- For Self-Issued OpenID Providers Loginbuddy uses the JWK that is included in the issued id_token

### /userinfo

Loginbuddy uses a provider issued access_token to retrieve the response of the providers /userinfo endpoint. This will be part of 
Loginbuddys response to the requesting client.

### /registration

If Loginbuddy is configured to support OpenID Connect Dynamic Registration it will register itself after requesting the OpenID Configuration document.

For the registration Loginbuddy creates a JSON document that includes:

- **redirect_uris**: a JSON array with one endpoint (ending in */callback*)
- **token_endpoint_auth_method**: *client_secret_post*

## Management Endpoints (inbound)

Loginbuddy is an ephemeral container having the idea to launch a new container to apply updated configurations. Nevertheless, for longer running instances 
a management API is provided that allows updates at runtime.

All management APIs are OAuth protected and need a valid access_token provided in the authorization header:

`Authorization: Bearer {access_token}`

**NOTE:** The management APIs are only supported if they are exposed via *discovery.json*:

```
  ...
  "management": {
    "configuration_endpoint": "https://local.loginbuddy.net/management/configuration",
    "runtime_endpoint": "https://local.loginbuddy.net/management/runtime"
  }
```

### /management/token

This endpoint issues access_token that can be used to access the management endpoints.

This endpoint supports *POST*.

In order to retrieve an access_token a client needs to be registered in *config.json*:

```
{
    "client_id": "configure-me",  // specify your client_id
    "client_secret": "configure-me",  // specify your client_secret
    "client_type": "confidential",  // the client has to be confidential
    "client_uri": "https://local.loginbuddy.net", // not used but required. Update the domain only
    "redirect_uri": "https://local.loginbuddy.net/management/callback", // not used but required. Update the domain only
    "providers": ["loginbuddy"] // 'loginbuddy' MUST be configured as the one and only provider. That provider configuration itself is not required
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
- 'authorization': body parameters 'client_id' and 'client_secret' may be used *instead* of the authorization header
- 'scope' (required) is a space-separated list of values. Valid values are listed further down
- 'resource' (required) identifies the resource for which this token is meant for
- 'grant_type' (required) must be 'client_credentials'
- 'nonce' (optional) is a unique value which will be included in the issued access_token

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
  "nonce": "the-optionally-given-value",
  "resource": "https://local.loginbuddy.net/management/configuration",
  "scope": "management.configuration.read.clients management.configuration.read.providers management.configuration.read.discovery management.configuration.read.properties"
}
```

When requesting the access_token for management purposes one of these resources may be referenced:

| Resource                       |Usage  | Comment                                                                                        |
|--------------------------------|-------|------------------------------------------------------------------------------------------------|
| {iss}/management/configuration | the resource to manage configurations | the resource must be specified in the discovery document. Replace {iss} with the actual value |
| {iss}/management/runtime       | the resource to manage runtime behaviour | the resource must be specified in the discovery document. Replace {iss} with the actual value |

### /management/configuration/{type}/{selector}

The access_token must be granted for the required scope and for the resource */management/configuration*.

#### Retrieving data using GET

Legend:
- X: required
- O: optional

|URL path parameter|Usage  |Comment|
|------------------|-------|-------|
|type              | X     |indicates the type of configuration. Valid values are: clients, providers, discovery, properties|
|selector          | X     |required to retrieve a client or provider. Either a 'client_id' or a 'provider'. 'all' to retrieve the complete list wit GET. Not required for 'discovery' or 'properties'|

Examples:
- `GET /management/configuration/{type}/{client_id}`
    - `GET /management/configuration/clients/myClientId`
- `GET /management/configuration/{type}/{provider}`
    - `GET /management/configuration/providers/server_loginbuddy`
- `GET /management/configuration/discovery`
- `GET /management/configuration/properties`

#### Replacing data using POST

For this method no {selector} is required. It allows a client to replace and update clients and providers with the given new list of values.

**NOTE:** in order to prevent accidental 'damage' Loginbuddy will not replace the client that was used for this request!

**NOTE:** Loginbuddy does not support POST out of the box. To enable it, a custom configuration loader is required. This loader can be specified as **loginbuddy.property**. To help 
develop a custom loader the module *net.loginbuddy.test* includes an example. This example is also used when running api tests.

#### Updating data using PUT

Similar to POST but no configuration will be replaced rather than updated. This may be used to add clients or providers.

### /management/runtime/{type}/{selector}

The access_token must be granted for the required scope and for the resource */management/runtime*.

#### Updating runtime data using GET

Legend:
- X: required
- O: optional

|URL path parameter|Usage  |Comment|
|------------------|-------|-------|
|type              | X     |indicates the type of runtime entity|
|selector          | X     |indicates the value for the given type|

Supported types, selectors and action. 'action' is required and attached as query parameter '?action=...':

|Type|Selector|Action|Comment|
|----|--------|------|-------|
|cache|providers|flush|Once Loginbuddy has loaded providers it won't load them again. Therefore, reloading provider configurations when using a custom loader has no effect. Use this action to flush the cache|

**NOTE:** If Loginbuddy has registered itself using the Dynamic Registration protocol, it will re-register itself once the cache got flushed and a client requires a dynamic registration! 

Examples:

- `GET /management/runtime/cache/providers?action=flush`
  - the next time a client sends an authorization request the provider configuration will be reloaded
  - there may be scenarios where clients/ users have to restart an authorization flow
  
The response includes the number of flushed providers or -1 if the number could not be calculated. For error cases status=400 with an error message is returned.

Examples:

- `200 {"cache": {"providers_flushed":-1}}`
- `200 {"cache": {"providers_flushed":3}}`
- `400 {"invalid_request": "given selector is not supported"}`

### Loginbuddy scopes

To handle management requests Loginbuddy supports its own scope values. Scopes are hierarchical and therefore support very broad but also very narrow use cases in regards to the management tasks.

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
|management.configuration.write|access to any write-only configuration APIs||
|management.configuration.write.clients|access to write-only client configuration APIs||
|management.configuration.write.providers|access to write-only providers configuration APIs||
|management.configuration.write.properties|access to write-only properties configuration APIs||
|management.configuration.write.discovery|access to write-only discovery configuration APIs||
|management.runtime|access to runtime management APIs||
|management.runtime.read|access to read-only runtime management APIs||
|management.runtime.write|access to write-only runtime management APIs||

Examples:

- `scope=management`  // a client having granted this scope can execute any supported management operation
- `scope=management.configuration.read`  // a client having granted this scope can execute any configuration read operation
- `scope=management.configuration.write.clients`  // a client having granted this scope can only execute write operation of clients 
- `scope=management.configuration.write scope=management.configuration.read`  // a client having granted these scopes can execute any read and write operation 

## Health checks

Loginbuddy supports two APIs to check for its status:

- `GET /status/liveness`
  - this returns 200, 'OK' as soon as Loginbuddy is able to return a response 
- `GET /status/health`
  - this returns 200, 'OK' as soon as Loginbuddy is configured and ready to serve requests
  - this returns 500, 'Unhealthy' until the configuration is completely loaded and applied 