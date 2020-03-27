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

## Building and using the development container of Loginbuddy:

I have only used Loginbuddy on a MacBook, if you run it on Windows, some instructions may need to be adjusted!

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
  - the following screen will display an image saying *FAKE* which is the demo provider. Just click it ... 
    - the demo takes you through the (simulated) typical authentication/ authorization flow
  - on the *EMail address* screen type an email address
  - on the *Password* screen type any sentence
  - confirm the consent screen
  - the response at the end is completely fake but it represents the type of message structure that can be expected by your client

That's it! In a real life scenario the *FAKE* image would be replaced by images of real providers!

**Tip**: if you build docker images often, run this command from time to time to remove *dangling* images: ```docker rmi $(docker images -f "dangling=true" -q)```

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