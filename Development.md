# Development

In this document you should find all details that are need to get started with developing clients or extending Loginbuddy.

**NOTE: This is a *Spring* free implementation! If your are looking for a Spring project, please search somewhere else! Loginbuddy 
is handcrafted, for the good and the bad!**

# How it's implemented

Loginbuddy is a java web application running in tomcat. The Docker image is based on tomcat:alpine. The Dockerfile shows all details.

It uses no database, only an internal cache. It runs with a security manager. All default tomcat applications are removed, only Loginbuddy is installed.

## OAuth 2.0, OpenID Connect

To make it easy for developers to leverage Loginbuddy it supports the authorization_code flow. This is different than in the original design, but it should lower the barrier for its adoption.

It also uses the authorization_code flow when communicating with OpenID Connect providers. However, that part is transparent to your client.

The token response that Loginbuddy produces contains the original response of the selected provider. In most cases it should match the specification as found in RFC 6749 (OAuth 2.0). 
Nevertheless, Loginbuddy adds more claims that represent one of its benefits. Here is a typical response as produced by an OAuth/ OpenID Connect provider: 

    {"access_token":"...", "refresh_token", "id_token":"...", scope":"...", "token_type":"Bearer", "expires_in": 3600}
    
To add value, Loginbuddy adds these claims (more explanations further down):

    { "details_provider": {...}, "details_loginbuddy": {...}, "details_normalized": {...} }
    
These added claims allow your application to extract user details without any further validations or API requests. Loginbuddy has done that for you already.    

## Token validation and security

Loginbuddy is made to follow best practices for OAuth and OpenID Connect. For that reason, Loginbuddy always follows this pattern:

### Provider authorization request (loginbuddy to provider)

- **response_type=code** or **response_type=id_token**: never using an implicit flow that return a token
- **nonce** and **state**: always uses these parameters to manage sessions and to verify that an id_token was made for it
- **PKCE (RFC 7636)**: always leverages PKCE (unless turned off explicitly)

### Provider token exchange (loginbuddy to provider)

- **PKCE**: completes the flow using PKCE
- **TLS/SSL**: only accepts https connections, does not communicate with servers that have self-signed certificates
- **id_token validation**: validates any received id_token (signature, nonce, iss, exp, aud, alg)

### Client authorization request (client to Loginbuddy)

Your client needs to execute an OAuth authorization request. Loginbuddy acts as an OAuth server and is implemented as such. Loginbuddy supports these parameters:

- **client_id, scope, response_type, code_challenge, code_challenge_method, redirect_uri, state, nonce, provider**

All of those parameters are used by Loginbuddy. In addition, the following parameters are accepted as-is and forwarded to the target provider:

- **id_token_hint, login_hint, prompt**

This should give your client great control over the flow.

### Client token exchange (client to Loginbuddy)

Loginbuddy will issue an authorization_code and expects your client to use it in exchange for the final response. Your client may send these parameters:

- **client_id, client_secret, redirect_uri, grant_type, code_verifier, code**

# Getting started with Loginbuddy development

To build Loginbuddy you need these tools:

- java jdk8
- maven
- docker
- docker-compose
- make // this is for you convenience. If not available its commands can be run manually

## Building and using the development container of Loginbuddy:

I have only used Loginbuddy on a MacBook, if you run it on Windows, some instructions may need to be adjusted!

* Preparation
	* Clone the Loginbuddy repo:  `git clone https://github.com/SaschaZeGerman/loginbuddy.git` 
	* Modify your hosts file, add **127.0.0.1 democlient.loginbuddy.net demoserver.loginbuddy.net local.loginbuddy.net**
	* For MacBooks this would be done at `sudo /etc/hosts`
* Run `make initialize_dev`
    * This will create a private key for development purposes
* Run `make build_all`
	* This will compile all sources and build new versions of Loginbuddy images
* Run `docker-compose -f docker-compose-demosetup.yml up`
	* This will launch the demo setup including Loginbuddy, the demo client and demo openID Provider
	* This will use ports 80 (http), 443 (https)
* Open a browser
	* Go to `https://democlient.loginbuddy.net`
	* The screen displays some info, select one of the *Demo Client* options (**NOTE: through out the flow you will have to confirm SSL violations 3 times since 3 systems are simulated!**)
	* The next screen displays a *Submit* button which initializes the authorization flow
	* The following screen will display an image saying *FAKE* which is the demo provider. Just click it ...
		* The demo takes you through the (simulated) typical authentication/ authorization flow
	* On the *EMail* address screen type an email address
	* On the *Password* screen type any sentence
	* Confirm the consent screen
	* The response at the end is completely fake but it represents the type of message structure that can be expected by your client

That's it! In a real life scenario the *FAKE* image would be replaced by images of real providers!

**Tip**: if you build docker images often, run this command from time to time to remove dangling images: `docker rmi $(docker images -f "dangling=true" -q)`

## Loginbuddy configuration

For more details on the configuration look at document: [Configuration](https://github.com/SaschaZeGerman/loginbuddy/wiki/Configuration).

To configure Loginbuddy three files are used:

- **./net.loginbuddy.service/src/main/resources/config.json**:
  - configure your clients as OAuth clients to Loginbuddy
  - configure supported OpenID Connect providers
- **./net.loginbuddy.service/src/main/resources/discovery.json**
  - configure Loginbuddys endpoints as specified in [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
  - Loginbuddy uses this by itself and publishes it via its own **/.well-known/openid-configuration** API
- **./net.loginbuddy.service/src/main/resources/permissions.policy**
  - this file handles so called *SocketPermissions*
  - Loginbuddy only connects to domains that are specified in this file
 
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

Jconsole can be used to connect to Loginbuddy and inspect the JVM:

```jconsole local.loginbuddy.net:9010```


## Loginbuddys response - an example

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

** To be continued ... !**