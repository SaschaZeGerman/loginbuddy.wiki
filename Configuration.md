# Configuration

Loginbuddy acts as an OpenID Provider (provider) proxy. Loginbuddy also tries to validate a request as strict as possible in order 
to reduce the number of invalid requests that are being send to providers. It is also built to be secure and therefore 
only supports https and runs with a security manager. By default, Loginuddy will not connect to any endpoint whatsoever.

Loginbuddy requires four items to be configured:

1. **OpenID Providers:** Providers that you want Loginbuddy to support
2. **Clients:** Clients of Loginbuddy (that would be your web application or single-page app (SPA) or any other client that you want to support)
3. **Permissions:** Endpoints you want Loginbuddy to connect to (this would be endpoints of supported providers) have to be registered (exception: dynamically registered providers)
4. **OpenID Connect Discovery:** Loginbuddy itself provides a **/.well-known/openid-configuration** endpoint and needs it for its own configuration

**Note:** Clients and providers are configured within the same file. It is called *config.json* and has this structure:

```{"loginbuddy": {"clients": [], "providers": []}}```

Below we will discuss the *providers* and *clients* section separately. At the end complete examples are shown.

For everything listed you'll find examples in the *demosetup* in the code repository (./docker-build/add-ons/demosetup). It really isn't that hard!

## Provider Configuration (Loginbuddy as Relying Party (RP))

This is required for outbound connections, as in Loginbuddy connecting to OpenID Providers.

**TIP:** Whatever you do, always use Loginbuddys demo setup to get started with any provider you want to support. No need to write a single line of code for your first steps!

Before you can configure anything in this section you need to sign up at providers you want to support. For each provider 
you need to register Loginbuddy as an OAuth client. There are some values you need to provide and others you will receive:

**You have to provide**

- **redirect_uri:** use *https://local.loginbuddy.net/callback* if you are using the demo setup. Otherwise, provide the value that matches your environment (https://{your-domain}/callback})
- **client_type:** confidential (most providers categorize this as *web application*)
- **response_type:** usually not a question, but, if you get to it, opt-in for *response_type=code* and *grant_type=authorization_code*. Sometimes this is also called *three-legged flow*
- **requested features:** at each provider, find the location where *openid connect* gets enabled!
- **client authentication methods:** this is even more rarely, but if you are asked how Loginbuddy authenticates itself at the providers token endpoint configure *client_secret_post* 
  - this setting is called *token_endpoint_auth_methods_supported* in OpenID Connect terms

**You will receive**

- **client_id:** this is the identifier which Loginbuddy uses to identify itself at the provider
- **client_secret:** since Loginbuddy is a confidential client it will receive a client_secret which it uses when exchanging an authorization_code for a token

If the provider supports OpenID Connect Discovery you will get:

- **OpenID Configuration endpoint:** this endpoint always ends in */.well-known/openid-configuration*. This is not always available, unfortunately
  - here is the example of googles endpoint: *[https://accounts.google.com/.well-known/openid-configuration]([https://accounts.google.com/.well-known/openid-configuration)*

If OpenID Connect Discovery is not supported you need to find:

- **issuer:** the value the OpenID Provider uses to identify itself. This is also used by Loginbuddy when validating id_token
- **authorization_endpoint:** Loginbuddy uses this to initiate the authorization_code flow
- **token_endpoint:** Loginbuddy uses this to exchange an authorization_code for a token response
- **userinfo_endpoint:** Loginbuddy sends a request here to retrieve user details. If this is not available, well, that info will not be retrieved
- **jwks_uri:** Logibuddy sends a request here to retrieve JSON Web Keys in order to validate id_token
  - if this is not available 1.) the provider either does not issue id_token or 2.) Loginbuddy is not able to validate received id_token

Now that you have registered Loginbuddy at the provider you can finally start configuring the file *config.json*. 

The overview below displays the JSON configuration keys within the section **loginbuddy/providers**.

- X: required
- O: optional
- ---: Not applicable

| keys                     | w/ OpenID Discovery | w/o OpenID Discovery   | Note  |
| ------------------------ |:-------------------:| :--------------------: | --- |
| provider                 | X                   | X                      | Loginbuddy uses this value (i.e. 'google') to identify the desired provider. MUST be unique within the file|
| issuer                   | X                   | X                      | MUST be obtained from the OP (This should match the value found within the OpenID Configuration file)|
| openid_configuration_uri | X                   | ---                    | Loginbuddy uses this absolute URI instead of concatenating {issuer}/.well-known/openid-configuration | 
| client_id                | X                   | X                      | MUST be obtained from the OP (Loginbuddy uses this to identity itself at the provider)|
| client_secret            | X                   | X                      | MUST be obtained from the OP. (Loginbuddy is a 'confidential' client and presents the client_secret when exchanging the 'code' for a token) |
| redirect_uri             | X                   | X                      | MUST point to Loginbuddy, e.g.: 'https://local.loginbuddy.net/callback'. The OP will send all responses to this endpoint |
| response_type            | O                   | O                      | Loginbuddy uses 'code' by default. 'id_token' is also supported. Any configuration here is ignored and meant for future purposes only. For those reasons this is optional |
| scope                    | O                   | O                      | In most cases this will be 'openid profile email'. This is also the default if it is left empty (This is a [,; ] separated list of values) |
| authorization_endpoint   | ---                 | X                      | Absolute URI of the authorization endpoint |
| token_endpoint           | ---                 | X                      | Absolute URI of the token endpoint |
| userinfo_endpoint        | ---                 | X                      | Absolute URI of the userinfo endpoint |
| jwks_uri                 | ---                 | X                      | Absolute URI of the jwks_uri for id_token (JWT) validations |
| response_mode            | O                   | O                      | This can take on 'query' or 'from_post'. This can be skipped in most cases, however, 'response_mode=form_post' is required for Sign In with Apple |
| mappings                 | O                   | O                      | Map claims of a provider response to default claims in Loginbuddy. This is useful for non-OpenID Connect compliant providers (details further down)|

**TIP:** You can also leverage [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html). If the target OpenID Provider supports this 
specification, you only need to configure these three values for that provider:

- **provider, issuer, openid_configuration_uri**

## Client Configuration

This is required for inbound connections, as in Loginbuddy receiving requests from clients.

As an OpenID Connect proxy Loginbuddy follows the specifications ([OAuth 2.0](https://tools.ietf.org/html/rfc6749), [OpenID Connect](https://openid.net/connect/)). The table below shows which values are required for each client to enable communication with Loginbuddy.

Note, here are guidelines for the value of *client_type*:
- **client_type=confidential:** use this only if your application is a web application or otherwise able to secure the client_secret!
- **client_type=public:** use this for any client that is as open as a book, i.e.: SPA, mobile apps, any other types of JavaScript clients  

The overview below displays the JSON configuration keys within the section **loginbuddy/clients**.

- X: required
- O: optional
- ---: Not applicable

| keys                     |  usage   | Note|
| ------------------------ |:--------:| --- |
| client_id                | X        | The value your application will use to identify itself (typically a UUID)|
| client_type              | X        | MUST specify if your client is 'public' or 'confidential'|
| redirect_uri             | X        | MUST point to your application! Loginbuddy will send responses to that API. This is a [,; ] separated list of values| 
| client_uri               | O        | Currently not in use. It should be the 'homepage' of the client|
| client_secret            | O        | MUST be specified if your 'client_type=confidential', i.e.: your application is running on a web server and is able to keep a secret|
| providers                | O        | An array of providers. If specified, this client is only able to use provides listed here|
| accept_dynamic_provider  | O        | If set to 'true' [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html) is supported for this client. Users will be able to provide their own provider *on the fly*|
| signed_response_alg      | O        | If set to 'RS256' Loginbuddy will sign its response as JWT and set the response content-type to *application/jwt*. Loginbuddys /jwks API contains the required public key to validate the JWT signature|

## OpenID Connect Discovery

This is required for inbound connections, as in Loginbuddy receiving requests from clients.

Loginbuddy provides an OpenID Connect Discovery endpoint but uses the configuration also for itself. For example, it picks up its own *issuer* value of this configuration.

The file is called *discovery.json*.

**Note:** Since Loginbuddy is a proxy some values cannot really be supported. However, some of those will be supported by extending the proxy functionality in the future.

- X: required
- O: optional
- ---: Not applicable - not in use

| keys                     |  usage   | Note|
| ------------------------ |:--------:| --- |
| issuer                   | X        | The scheme, domain and port where Loginbuddy is available|
| response_types_supported | X        | MUST be 'code' as only value in a JSON array|
| grant_types_supported    | X        | MUST be 'authorization_code' as only value in a JSON array| 
| authorization_endpoint   | X        | MUST be the combination of {issuer}/authorization|
| token_endpoint_auth_methods_supported | X        | One or both of 'client_secret_post','client_secret_basic'. Relevant for 'client_type=confidential' in a JSON array|
| token_endpoint           | O        | MUST be the combination of {issuer}/token|
| scopes_supported         | O        | MUST be the ones your client should be able to use. In most cases 'openid email profile' as a JSON array|
| code_challenge_methods_supported      | O        | MUST be 'S256'. Loginbuddy supports [PKCE](https://tools.ietf.org/html/rfc7636) but not algorithm 'NONE'|
| service_documentation    | O        | Provide an endpoint where clients can take a user for further documentations|
| id_token_signing_alg_values_supported | --- | Loginbuddy is not issuing JWT yet|
| subject_types_supported  | ---        | Loginbuddy does not manage users therefor this is not relevant|
| jwks_uri                 | ---        | An endpoint is provided at {issuer}/jwks_uri but is not implemented|
| userinfo_endpoint        | O          | Loginbuddy will forward a request to the provider that issued the given access_token. NOTE: only right after the access_token was given by the provider|
| signing_alg_values_supported | O | An array of algorithms that Loginbuddy supports for responding with a signed JWT. Currently RS256 is the only supported|
| pushed_authorization_request_endpoint | O | The endpoint that supports oauth pushed authorization requests. This is the combination of {issuer}/pauthorize|

## Permissions

This is required for outbound connections, as in Loginbuddy connecting to providers.

As previously mentioned, Loginbuddy runs with a security manager enabled. For that reason it will not connect to any endpoint by default.

To enable endpoints, so called *SocketPermissions* must be configured. To keep it simple all other permissions are configured out of the box.

The file is called *permissions.policy*. It adheres to the Java policy file format. When Loginbuddy starts up that file is merged 
to the existing permissions file. There is nothing else you need to do except for specifying target endpoints.

You should progress as follows:

- in a browser, connect to the providers OpenID Connect Discovery endpoint and look at the response 
- copy all domains of these endpoints:
  - the domain from which you retrieve the OpeID Discovery document itself
  - token_endpoint
  - userinfo_endpoint
  - jwks_uri
  
If your provider has no OpenID Connect Discovery endpoint, copy all domains that you specified manually for the providers configuration.

In the case of google that would be these domains (Note, these may change over time!):

- accounts.google.com, oauth2.googleapis.com, openidconnect.googleapis.com, www.googleapis.com

The matching permissions.policy file looks like this:

    grant codeBase "file:${catalina.home}/webapps/ROOT/-" {
        permission java.net.SocketPermission "accounts.google.com", "connect,resolve";
        permission java.net.SocketPermission "oauth2.googleapis.com", "connect,resolve";
        permission java.net.SocketPermission "openidconnect.googleapis.com", "connect,resolve";
        permission java.net.SocketPermission "www.googleapis.com", "connect,resolve";
    };  

In addition, of course, Loginbuddy will not connect to any endpoint that uses self-signed certificates (by default)!

## Loginbuddy properties

Loginbuddy uses a properties file for configurations such as authorization_code lifetimes. There is no need to modify this file by default. If you want to configure it,
 the file is called **loginbuddy.properties**. 

## Examples

### config.json

- public client
  - with provider restrictions
- confidential client
  - without provider restrictions
- provider without support for OpenID Connect Discovery 
- provider with support for OpenID Connect Discovery
 
        {
            "loginbuddy": {
                "clients": [{
                        "client_id": "clientIdForTestingPurposes",
                        "client_type": "public",
                        "client_uri": "https://democlient.loginbuddy.net",
                        "redirect_uri": "https://democlient.loginbuddy.net/callback,https://local.soapui.com/redirect",
                        "providers": ["server_loginbuddy", "google"]
                    },
                    {
                        "client_id": "clientIdForTestingPurposesConfidential",
                        "client_secret": "myFancyAndSecureClientSecret",
                        "client_type": "confidential",
                        "client_uri": "https://democlient.loginbuddy.net",
                        "redirect_uri": "https://democlient.loginbuddy.net/callback",
                        "accept_dynamic_providers": true,
                        "signed_response_alg": "RS256"
                    }
                ],
                "providers": [{
                        "provider": "server_loginbuddy",
                        "issuer": "https://demoserver.loginbuddy.net",
                        "client_id": "loginbuddy_demoId",
                        "client_secret": "loginbuddy_demoSecret",
                        "authorization_endpoint": "https://demoserver.loginbuddy.net/authorize",
                        "token_endpoint": "https://demoserver.loginbuddy.net/token",
                        "userinfo_endpoint": "https://demoserver.loginbuddy.net/userinfo",
                        "jwks_uri": "https://demoserver.loginbuddy.net/jwks",
                        "scope": "openid profile email",
                        "response_type": "code",
                        "redirect_uri": "https://local.loginbuddy.net/callback"
                    },
                    {
                        "provider": "google",
                        "issuer": "https://accounts.google.com",
                        "openid_configuration_uri": "https://accounts.google.com/.well-known/openid-configuration",
                        "client_id": "clientIdFromGoogle",
                        "client_secret": "clientSecretFromGoogle",
                        "response_type": "code",
                        "redirect_uri": "https://local.loginbuddy.net/callback"
                    }
                ]
            }
        }

### discovery.json

- Minimal, only values that are actually supported by Loginbuddy

        {
          "issuer": "https://{your-domain}",
          "response_types_supported": ["code"],
          "grant_types_supported": ["authorization_code"],
          "token_endpoint_auth_methods_supported": ["client_secret_post","client_secret_basic"],
          "scopes_supported": ["openid","email","profile"],
          "authorization_endpoint": "https://{your-domain}/authorize",
          "token_endpoint": "https://{your-domain}/token",
          "service_documentation": "https://github.com/SaschaZeGerman/loginbuddy",
          "code_challenge_methods_supported": ["S256"],
          "signing_alg_values_supported": ["RS256"],
          "pushed_authorization_request_endpoint": "https://{your-domain}/pauthorize"
        }

### permissions.policy

- support for demoserver.loginbuddy.net, loginbuddy-oidcdr, google, GitHub

        grant codeBase "file:${catalina.home}/webapps/ROOT/-" {
            permission java.net.SocketPermission "demoserver.loginbuddy.net", "connect,resolve";
            permission java.net.SocketPermission "loginbuddy-oidcdr", "connect,resolve";
            permission java.net.SocketPermission "accounts.google.com", "connect,resolve";
            permission java.net.SocketPermission "oauth2.googleapis.com", "connect,resolve";
            permission java.net.SocketPermission "openidconnect.googleapis.com", "connect,resolve";
            permission java.net.SocketPermission "www.googleapis.com", "connect,resolve";
            permission java.net.SocketPermission "github.com", "connect,resolve";
            permission java.net.SocketPermission "api.github.com", "connect,resolve";
        };

### Mapping

Some providers do not adhere to the OpenID Connect specification when it comes to naming claims. That causes problems for clients because these now have to match 
claims to certain values. For example, a provider may use *first_name* instead of *given_name*.

This can be compensated with simple mappings. The JSON key **config.providers[x].mappings** can be configured to translate a provider-claim to an OpenID Connect-claim. 
Loginbuddys response to a client will include an element named *details_normalized* which contains those normalized values. This allow the receiving client to always reference the same claims, now matter which provider was chosen by the user.

Loginbuddy uses this method: *normalizeDetails(JSON mappings, JSON loginbuddyResponse)*. Generally, a mapping works like this:

- set **mappings.key.value** to **loginbuddyResponse.key.value**
- the name **mappings.key** will later be available as **details_normalized.mappings.key**

To get started, here is an example mapping with GitHubs. Whatever is shown in the 'value' field references a key in the userinfo response:

```
...
"mappings": {
  "target-claim": "source-claim",                           // example        = generally, select a target-claim to be set to a source-claim       
  "name": "$.details_provider.userinfo.name",               // name           = userinfo.name.value
  "given_name": "$.details_provider.userinfo.name:[0]",     // given_name     = userinfo.name.value.split(" ")[0] -- GitHub does not provide a specific value for 'first_name'. We split 'name' by space (' ') and use the first part
  "family_name": "$.details_provider.userinfo.name:[1]",    // family_name    = userinfo.name.value.split(" ")[1] -- GitHub does not provide a specific value for 'last_name'. We split 'name' by space (' ') and use the second part
  "picture": "",                                            // Github does not provide a pictureURL, nothing to map
  "email": "$.details_provider.userinfo.login",             // email          = userinfo.login.value  -- The field 'email' has always been empty during my tests. Therefore we set the value to 'login' and let the app handle the fact that the value is not an email
  "email_verified": "asis:true",                            // email_verified = true -- GitHub does not provide a value. We tell mapping to use 'true' as-is, no translation
  "provider": "$.details_provider.provider",                // provider       = github -- this is Loginbuddy specific. We tell mapping to use the current provider
  "sub": "$.details_provider.userinfo.id"                   // sub            = userinfo.id.value
}
```

That example shows all possible mapping rules:

- **source-claim**: Loginbuddy uses JSON path expressions on the response it is building itself just before it adds *details_normalized*
- **source-claim:[index]**: Loginbuddy splits the value by space (' ') which was selected by the source-claim and uses the part found as index (starting by zero)
- **asis:value**: we advise Loginbuddy to use *value* literally, as-is with no translation. Use this for hard coded values

**Note**: all values are translated to strings! If your application needs other data types, it has to parse the value to that.

To make life simple, the key *details_normalized* is always included in Loginbuddys token response and supports a default mapping.

## Other configurations

### Provider images

Loginbuddy is generating a simple web site that allows users to select their favourite provider. By default, Loginbuddy will also display a 
matching image if one was provided. To enable the images do the following

- configure a name for your supported provider in *config.json*
  - ... "provider": "server_loginbuddy" ...
- download or create an image named {provider}.png, i.e.: server_loginbuddy.png
- place that image in */web/images* of Loginbuddys directories

Loginbuddy will now pick-up that image the next time the web site is shown (after a restart).

## Loginbuddy Demosetup

For more details on how to map files via volumes, how to configure *config.json, discovery.json, permissions.json* check out
 the demo configuration found at:
 
 - **./docker-build/add-ons/demosetup**