# Welcome to the Loginbuddy wiki!

# What is Loginbuddy

Loginbuddy is an OpenID Connect proxy (OpenID Provider (OP) and Relying Party (RP)) that can be used as proxy between an application (your application) and 
an OpenID Provider. This is useful for cases where social login should be an option for users to login to your 
application. Loginbuddy supports the authorization_code flow in both roles, as an OP and as an RP. The advantage for you is that you do not need 
to implement your application against multiple providers but against loginbuddy only.

# How it's implemented

Loginbuddy is a java web application running in tomcat. The Docker image is based on tomcat:alpine. The Dockerfile shows all details.

It uses no database, only an internal cache. It runs with a security manager. All default tomcat applications are removed, only loginbuddy is installed.

## OAuth 2.0, OpenID Connect

To make it easy for developers to leverage loginbuddy it supports the authorization_code flow. This is different than in the original design, but it should lower the barrier for its adoption.

It also uses the authorization_code flow when communicating with OpenID Connect providers. However, that part is transparent to your client.

The token response that loginbuddy produces contains the original response of the selected provider. In most cases it should match the specification as found in RFC 6749 (OAuth 2.0). 
Nevertheless, loginbuddy adds more claims that represent one of its benefits. Here is a typical response as produced by an OAuth/ OpenID Connect provider: 

    {"access_token":"...", "refresh_token", "id_token":"...", scope":"...", "token_type":"Bearer", "expires_in": 3600}
    
To add value, loginbuddy adds these claims (more explanations further down):

    { "details_provider": {...}, "details_loginbuddy": {...}, "details_normalized": {...} }
    
These added claims allow your application to extract user details without any further validations or API requests. Loginbuddy has done that for you already.    

## Token validation and security

Loginbuddy is made to follow best practices for OAuth and OpenID Connect. For that reason, loginbuddy always follows this pattern:

### Provider authorization request (loginbuddy to provider)

- **response_type=code**: never using an implicit flow
- **nonce** and **state**: always uses these parameters to manage sessions and to verify that an id_token was made for it
- **PKCE (RFC 7636)**: always leverages PKCE

### Provider token exchange (loginbuddy to provider)

- **PKCE**: completes the flow using PKCE
- **TLS/SSL**: only accepts https connections, does not communicate with servers that have self-signed certificates
- **id_token validation**: validates any received id_token (signature, nonce, iss, exp, aud, alg)

### Client authorization request (client to loginbuddy)

Your client needs to execute an OAuth authorization request. Loginbuddy acts as an OAuth server and is implemented as such. Loginbuddy supports these parameters:

- **client_id, scope, response_type, code_challenge, code_challenge_method, redirect_uri, state, nonce, provider**

All of those parameters are used by loginbuddy. In addition, the following parameters are accepted as-is and forwarded to the target provider:

- **id_token_hint, login_hint, prompt**

This should give your client great control over the flow.

### Client token exchange (client to loginbuddy)

Loginbuddy will issue an authorization_code and expects your client to use it in exchange for the final response. Your client may send these parameters:

- **client_id, client_secret, redirect_uri, grant_type, code_verifier, code**

# Getting started with Loginbuddy development

To build loginbuddy you need these tools:

- java jdk8
- maven
- docker
- docker-compose

## Building and using the development container of loginbuddy:

I have only used loginbuddy on a MacBook, if you run it on Windows, some instructions may need to be adjusted!

- Preparation
  - modify your hosts file, add **127.0.0.1 democlient.loginbuddy.net demoserver.loginbuddy.net local.loginbuddy.net**
  - for MacBooks this would be done at ```sudo /etc/hosts```
- Run ```mvn clean install```
  - this will compile all sources
- Run ```docker-compose -f docker-compose-demosetup-dev.yml build --no-cache```
  - this will simply build the docker image (without a tag)
- Run ```docker-compose -f docker-compose-demosetup-dev.yml up```
  - this will launch a container, configured for remote debugging and JMX support
  - this will also create a private key within the container, on the fly, used for testing and development purposes. See 'docker-build/add-ons/demosetup/loginbuddy.sh' for details
  - this will use ports 80 (http), 443 (https), 8000 (remote debugging), 9010 (jmx)
- Open a browser
  - go to **https://democlient.loginbuddy.net**
  - the screen displays some info, click *Demo Client* (**NOTE**: you will have to confirm SSL violations 3 times since 3 systems are simulated!)
  - the next screen displays parameters that client would usually send. Simply click *Submit*
  - the following screen will display an image saying *fake* which is the demo provider. Just click it ... 
    - the demo takes you through the (simulated) typical authentication/ authorization flow
  - on the *EMail address* screen type an email address
  - on the *Password* screen type any sentence
  - confirm the consent screen
  - the response at the end is completely fake but it represents the type of message structure that can be expected by your client

That's it! In a real life scenario the *fake* image would be replaced by images of real providers!

## Loginbuddy configuration

To configure loginbuddy three files are used:

- **./net.loginbuddy.service/src/main/resources/config.json**:
  - configure your clients as OAuth clients to loginbuddy
  - configure supported OpenID Connect providers
- **./net.loginbuddy.service/src/main/resources/discovery.json**
  - configure loginbuddys endpoints as specified in [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
  - logibuddy uses this by itself and publishes it via its own **/.well-known/openid-configuration** API
- **./docker-build/add-ons/server/catalina.policy**
  - this file handles permissions including SocketPermissions
  - loginbuddy only connects to domains that are specified in this file
 
## Adding an OpenID Provider

Loginbuddy is able to communicate with any OpenID Provider (OP). To enable any of those three steps are required:

- update loginbuddies client/ provider configuration
- register domains that will be used
- provide a provider-image to be displayed to your users

To get started, I recommend to extend the demosetup!

### Step 1: Provider configuration

- you need to register loginbuddy as an OAuth client at desired providers. Registration at a provider includes these steps:
  - register a *web application*. In OAuth terms, loginbuddy is a *confidential* client
  - note the created **client_id, client_secret**
  - register **https://local.loginbuddy.net/callback** as redirect_uri (reply_url) to make your life simple while you are getting started, at least during your first steps with loginbuddy
    - I own the domain **loginbuddy.net**. I have not registered the subdomains **democlient.loginbuddy.net, demoserver.loginbuddy.net, local.loginbuddy.net** so they are safe to use for testing/ development purposes

Once registered, update this file: ```./docker-build/add-ons/demosetup/config.json```. It has two main sections:

1. **loginbuddy/clients**: this is an array of your clients (applications) that may use loginbuddy (client to loginbuddy)
2. **loginbuddy/providers**: an array of OpenID Providers (OP) (loginbuddy to provider). This section required the values of the provider

The complete document looks like this:

```
{
  "loginbuddy": {
    "clients": [{
        "client_id": "...",
        "client_secret": "...",
        "client_type": "...",
        "client_uri": "...",
        "redirect_uri": "...",
        "providers": ["..."]
    }],
    "providers": [{
        "provider": "provider",
        "issuer": "https://......",
        "client_id": "...",
        "client_secret": "...",
        "redirect_uri": "...",
        "response_type": "code",
        "scope": "...",
        "openid_configuration_uri": "https://..."
        "authorization_endpoint": "https://...",
        "token_endpoint": "https://...",
        "userinfo_endpoint": "https://...",
        "jwks_uri": "https://...",
        "mappings": {
            "name": "...",
            "given_name": "...",
            "family_name": "...",
            "picture": "...",
            "email": "...",
            "email_verified": "...",
            "provider": "...",
            "sub": "..."
      }
	}]
  }
}
```

The required configuration depends on the use case, the type of client and the type of provider (OpenID Connect compliant or not).

The overview below displays the JSON configuration keys within **loginbuddy/clients**.

- X: required
- O: optional
- ---: Not applicable

| keys                     |  usage   | Note|
| ------------------------ |:--------:| --- |
| client_id                | X        | The value your application will use to identify itself (typically a UUID)|
| client_type              | X        | This MUST specify if your client is 'public' or 'confidential'|
| redirect_uri             | X        | This MUST poing to your application! Loginbuddy will send responses to that API. This is a [,; ] separated list of values| 
| client_uri               | O        | Currently not in use. It should be the 'homepage' of the client|
| client_secret            | O        | This MUST be specified if your 'client_type=confidential', i.e.: your application is running on a web server and is able to keep a secret (typically a UUID)|
| providers                | O        | A an array of providers. If specified, this client is only able to use provides listed here|

The overview below displays the JSON configuration keys within **loginbuddy/providers**. Depending on the support for [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) some keys may not be required:

- X: required
- O: optional
- ---: Not applicable

| keys                     | w/ OpenID Discovery | w/o OpenID Discovery   | Note  |
| ------------------------ |:-------------------:| :--------------------: | --- |
| provider                 | X                   | X                      | Loginbuddy uses this value (i.e. 'google') to identify the desired provider. MUST be unique within the file|
| issuer                   | X                   | X                      | This MUST be obtained from the OP (This should match the value found within the OpenID Configuration file)|
| client_id                | X                   | X                      | This MUST be obtained from the OP (Loginbuddy uses this to identity itself at the provider)|
| client_secret            | X                   | X                      | This MUST be obtained from the OP. (Loginbuddy is a 'confidential' client and presents the client_secret when exchanging the 'code' for a token) |
| redirect_uri             | X                   | X                      | This MUST point to loginbuddy, e.g.: 'https://local.loginbuddy.net/callback'. The OP will send all responses to this API |
| openid_configuration_uri | X                   | ---                    | Loginbuddy uses this absolute URI instead of concatenating {issuer}/.well-known/openid-configuration | 
| response_type            | O                   | O                      | Loginbuddy always uses 'code'. Any configuration here is ignored and meant for future purposes only. For those reasons this is optional |
| scope                    | O                   | O                      | In most cases this will be 'openid profile email'. This is also the default if it is left empty (This is a [,; ] separated list of values) |
| authorization_endpoint   | ---                 | X                      | An absolute URI of the authorization endpoint |
| token_endpoint           | ---                 | X                      | An absolute URI of the token endpoint |
| userinfo_endpoint        | ---                 | X                      | An absolute URI of the userinfo endpoint |
| jwks_uri                 | ---                 | X                      | An absolute URI of the jwks_uri for id_token (JWT) validations |
| mappings                 | O                   | O                      | Map claims of a provider response to default claims in loginbuddy. This is useful for non-OpenID Connect compliant providers|

#### Mappings

Some providers do not adhere to the OpenID Connect specification when it comes to naming claims. That causes problems for clients because these now have to match 
claims to certain values. For example, a provider may use *first_name* instead of *given_name*.

This can be compensated with simple mappings. The JSON key **config.providers[x].mappings** can be configured to translate a provider-claim to an OpenID Connect-claim. The response key *details_normalized* will contain those normalized values.

Loginbuddy uses this method: *normalizeDetails(String provider, JSON mappings, JSON userinfo)*. Generally, a mapping works like this:

- set **mappings.key.value** to **userinfo.key.value**
- the name **mappings.key** will later be available as **details_normalized.mappings.key**

To get started, here is an example mapping with GitHubs userinfo response. Whatever is shown in the 'value' field references a key in the userinfo response:

```
...
"mappings": {
  "name": "name",                  // name           = userinfo.name.value
  "given_name": "name[0]",         // given_name     = userinfo.name.value.split(" ")[0] -- GitHub does not provide a specific value for 'first_name'. We split 'name' by space (' ') and use the first part
  "family_name": "name[1]",        // family_name    = userinfo.name.value.split(" ")[1] -- GitHub does not provide a specific value for 'last_name'. We split 'name' by space (' ') and use the second part
  "picture": "",                   // Github does not provide a pictureURL, nothing to map
  "email": "login",                // email          = userinfo.login.value  -- The field 'email' has always been empty during my tests. Therefore we set the value to 'login' and let the app handle the fact that the value is not an email
  "email_verified": "asis:true",   // email_verified = true -- GitHub does not provide a value. We tell mapping to use 'true' as-is, no translation
  "provider": "asis:github",       // provider       = github -- this is loginbuddy specific. We tell mapping to use 'github' as-is, no translation
  "sub": "id"                      // sub            = userinfo.id.value
}
```

That example shows all possible mapping rules:

- **key**: loginbuddy finds the value *userinfo.key.value* and uses that
- **key[index]**: loginbuddy splits the value, found for key, by space (' ') and uses the part found as index (starting by zero)
- **asis:value**: we advise loginbuddy to use *value* literally, as-is with no translation. USe this for hard coded values

**Note**: all values are translated to strings! If your application needs other datatypes, it has to parse the value to that.

To make life simple, the key *details_normalized* is always included in loginbuddys token response and supports a default mapping.

### Step 2: Configuration - security manager

As I mentioned above, the security manager makes the life a little more difficult. Open this file:

- **docker-build/add-ons/demosetup/catalina.policy**

Search for **[Loginbuddy]**. The section below that label requires additional entries if new providers are used. Simply add a 
SocketPermission as done already in that section. If you try it without, you will see how the container fails to connect.
**TIP:** Find out what the domains are when loginbuddy connects to **{config.json.openid_configuration_uri}**, **{config.json.TOKEN_ENDPOINT}, {config.json.USERINFO_ENDPOINT}, {config.json.JWKS_ENDPOINT}** 

### Step 3: Provider image

To keep things simple, loginbuddy looks up provider images by name.

For each provider (as named in the config.json file) create an image with this name: **{config.json.PROVIDER}.png**. Place the image here: **net.loginbuddy.service/web/images**.

For example: provider=awesome_provider. Create an image: ./web/images/awesome_provider.png.

With that, **rebuilt loginbuddy as shown above** and give it a try!

### Debugging

If you are using IntelliJ, create a Remote Debug configuration like this:

```
Run Configurations .... Remote ... Debug: -agentlib:jdwp=transport=dt_socket,address=8000,suspend=n,server=y
```

Here is an image:

[IntelliJ - Debug Configuration - 01:](doc/intellij_remote_debugging.png)

After you have launched the container, click the **Debug** button in IntelliJ's UI. You will now be connected and are able to 
debug any code found in **src/main/***.

### JMX

Jconsole can be used to connect to loginbuddy and inspect the JVM:

```jconsole local.loginbuddy.net:9010```

## Building clients (applications) that connect to Loginbuddy

**TIP:** Use the demosetup at **https://democlient.loginbuddy.net** to try out your configurations with your desired providers. 
This gives you an idea how loginbuddy works without having to write a single line of code!

Another advantage is that the democlient displays loginbuddys response as it is given to 
your client. You know exactly what to expect!

Once you have done that, get going, it is easy! 

Loginbuddy is an API based solution which means no special libraries are required.

Loginbuddy provides exactly one API to initialize the flow. This is the OAuth authorization_code flow.
Loginbuddy implements an authorization endpoint that adheres to OAuth 2.0 and OpenID Connect. This makes it very easy to use loginbuddy with existing clients that already speak OAuth.

### Building a request

**Authorization request**

- URL: /authorize
- Method: POST | GET
- Content-Type: application/x-www-form-urlencoded
- Parameters:
  * *client_id*: this MUST match one of the values configured in **config.json[loginbuddy.clients.client_id]**
  * *response_type*: this MUST match one of the values configured in **discovery.json** (**Note**: only 'code' is supported right now, any other value will create problems)
  * *redirect_uri*: this is required for *public* clients, optional otherwise. The value MUST match one redirect_uri as configured in **config.json[loginbuddy.clients.redirect_uri]**
  * *state*: (optional) opaque to loginbuddy. Loginbuddy will attach the value as-is to any responses via a redirect_uri
  * *code_challenge* and *code_challenge_method* (optional but recommended) support for PKCE. **NOTE:** only 'code_challenge_method=S256' is supported!
  * *scope*: (optional) required for public clients. A [,; ] separated list of values (or a subset) as configured in the **discovery.json**. (currently validated but ignored)
  * *nonce*: (optional) if provided, it will be placed in loginbuddys response and found in the id_token issued by the selected provider
  * *prompt*: (optional) this will be passed on to the selected provider
  * *login_hint* (optional) this will be passed on to the selected provider
  * *id_token_hint* (optional) this will be passed on to the selected provider
  * *provider* (optional): if provided, it must match one of the values configured at **config.json[loginbuddy.providers]**. If 
  this value is provided loginbuddy will skip the **provider-selection-screen**. **TIP**: use this feature if your client displays the screen of available providers itself. Forward the selected value as *provider* to loginbuddy

**OAuth dance between loginbuddy, resource_owner and OpenID Provider**

- there is nothing your application has to do. Just sit and wait
- once loginbuddy completes the flow with the provider it continues

**Response** to your redirect_uri of your application, after the login process has finished

- {your-redirect_uri}?code={code}&state={state}
  - *code*: Loginbuddy issues an authorization_code
  - *state*: as initially provided

**Token request**

- URL: /token
- Method: POST
- Content-Type: application/x-www-form-urlencoded
- Parameters:
  * *client_id*: (required), MUST match the value of the original authorization request
  * *client_secret*: (optional), required for *confidential* clients
  * *grant_type*: (required) this MUST match one of the values configured in **discovery.json** (**Note**: only *authorization_code* is supported right now, any other value configured in the discovery document will create problems)
  * *code*: (required) the issued code that was received via the redirect_uri at the authorization request
  * *redirect_uri*: (optional) required if it was given in the original authorization request. It MUST also match the original value
  * *code_verifier*: (optional) required if the initial flow was initiated leveraging PKCE
  
**Response**

- a JSON message that contains the original response of the provider. In addition, loginbuddy adds some values

```
{
    "access_token": "provider-access-token",
    "refresh_token": "provider-refresh-token",
    "scope": "provider-granted-scope",
    "expires_in": 3600,
    "token_type": "Bearer",
    "id_token": "provider-id-token",
    "details_provider": {
        "id_token_payload": {
            "all-claims": "content-of-validated-id-token"  // empty if no id_token was issued or if the validation failed
        },
        "userinfo": {
            "all-claims": "content-of-userinfo-response"
        },
        "provider": "chosen-provider"
    },
    "details_loginbuddy":{
        "iss": "loginbuddy-instance-as-cofigured-in-discovery.json",
        "nonce": "given-nonce",  // as given by your client. A login generated value otherwise
        "iat": 1234567890,
        "aud": "given-client-id"
    },
    "details_normalized": {
        "name": "...",
        "given_name": "...",
        "family_name": "...",
        "picture": "...",
        "email": "...",
        "email_verified": "...",
        "provider": "...",
        "sub": "..."
    }
}
```

That's all!