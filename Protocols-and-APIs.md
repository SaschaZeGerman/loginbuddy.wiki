# Supported Protocols and APIs

This guide explains how Loginbuddy supports inbound and outbound traffic.

All together, these specifications are referenced:
- [OAuth 2.0](https://tools.ietf.org/html/rfc6749)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)
- [PKCE](https://tools.ietf.org/html/rfc7636)

## Message flows

- **inbound:** authorization_code flow, optionally with PKCE
- **outbound:** authorization_code flow, always with PKCE

## Endpoints (inbound)

**Notes:**
- any parameter can be provided once only. If a parameter is provided multiple times Loginbuddy will fail the request!
- only *response_type=code* and *grant_type=authorization_code* are supported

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
|scope        | O     |MUST match at least one value as configured in *discovery.json*|   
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

- *details_provider*: the id_token payload, the userinfo payload, the chosen provider  
- *details_loginbuddy:* specifics about the Loginbuddy instance such as the *issuer*'
- *details_normalized:* in cases where providers do not provide OpenID Connect compliant claims, a normalized version can be found here

More details on responses can be found in the *Configuration* document.

### /discovery

This endpoint can be used with *GET* and does not require any incoming parameters.

The response is of *content-type=application/json* and contains the configured discovery document (*discovery.json*)

### /userinfo

Loginbuddy exposes this endpoint but only returns a *not yet implemented* message. Just for fun, call it and check the HTTP status code!

### /jwks_uri

Loginbuddy exposes this endpoint but only returns a *not yet implemented* message. Just for fun, call it and check the HTTP status code!

## Endpoints (outbound)

### /authorize

Loginbuddy uses the same parameters, always:

|Parameter     |Usage  |Comment|
|--------------|-------|-------|
|client_id     | X     |As configured in *config.json* for the selected provider|
|redirect_uri  | X     |As configured in *config.json* for the selected provider|
|scope         | X     |As configured in *config.json* for the selected provider. 'openid email profile' if left empty|   
|response_type | X     |'code'|
|nonce         | X     |Used from the incoming clients request. A generated value otherwise|
|prompt        | X     |As given by the client. Empty otherwise|
|login_hint    | X     |As given by the client. Empty otherwise|
|id_token_hint | X     |As given by the client. Empty otherwise|
|state         | X     |Generated per authorization request|
|code_challenge| X     |Generated per authorization request|
|code_challenge_method | X |'S256'|

### /token

|Parameter    |Usage  |Comment|
|-------------|-------|-------|
|client_id    | X     |As configured in *config.json* for the selected provider|
|client_secret| X     |As configured in *config.json* for the selected provider|
|grant_type   | X     |'authorization_code'|
|code         | X     |As given by the provider|
|redirect_uri | X     |As configured in *config.json* for the selected provider|
|code_verifier| X     |Required if a 'code_challenge' was provided at the original authorization_code request|

### /jwks_uri

Loginbuddy downloads the JSON Web Keys in order to validate issued id_token. Loginbuddy will send a request only if an id_token has been issued.
Loginbuddy does not accept id_token that were signed with *alg=none*.

### /userinfo

Loginbuddy uses an issued access_token to retrieve the response of the providers /userinfo endpoint. This will be part of 
Loginbuddys response to the requesting client.