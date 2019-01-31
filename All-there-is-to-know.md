# Welcome to the Loginbuddy wiki!

# What is Loginbuddy

Loginbuddy is a OpenID Connect client (Relying Party, RP) that can be used as proxy between an application (your application) and 
an OpenID Provider. This is useful for cases where social login should be an option for users to login to your 
application. Your application needs to make two simple calls only and the response will be users details. Loginbuddy 
takes care of the complete OAuth/ OpenID Connect protocol.

# How it's implemented

Loginbuddy is a simple java web application running in tomcat. The Docker image is based on tomcat:alpine. The Dockerfile shows all details.

It uses no database, only an internal cache. It runs with a security manager (this makes life a little more complicated, but hey, 
it would be too easy otherwise)! All default tomcat applications are removed, only loginbuddy is installed.

When loginbuddy communicates with an OpenID Provider it always uses:
- **response_type=code** including the parameters *nonce* and *state*
- **PKCE (RFC 7636)**
- **TLS/SSL** when exchanging the *code* for an *access_token*  

After receiving the token response loginbuddy:
- validates the **id_token** (signature, nonce, iss, exp, aud)
- sends a request to **/userinfo**
- does **NOT** cache or persist the access_token or refresh_token. Those token are also not returned to the calling client

Loginbuddy creates a JSON response for the client that includes:
- the **id_token payload** (if the id_token validation did not fail)
- the **id_token** itself
- the result of the call to **/userinfo**
- other details that are loginbuddy specific

However, loginbuddy creates a **code** first, issues that to the client. The client has to exchange that for the complete response message.

Loginbuddy only communicates via **TLS/SSL**.

Loginbuddy itself can be configured easily to use a certificate signed by **Let's Encrypt**. This allows you to run loginbuddy 
in public with no TLS/SSL issues!

With that, it follows best practices for OAuth and OpenID Connect.

# Getting started with Loginbuddy development

To build loginbuddy you need these tools:

- java jdk8
- maven
- docker
- docker-compose

## Building and using the development container of loginbuddy:

I have only used loginbuddy on a MacBook, if you run it on Windows, some instructions may need to be adjusted!

- Preparation
  - modify your hosts file, add **127.0.0.1 local.loginbuddy.net server.loginbuddy.net**
  - for MacBooks this would be done at ```sudo /etc/hosts```
- Run ```mvn clean package```
  - this will compile all sources and it will copy the content of **./web** to **./docker-build/add-ons/web**
  - that web content is used when the docker image is built
- Run ```docker-compose -f docker-compose-dev.yml build --no-cache```
  - this will simply build the docker image (without a tag)
- Run ```docker-compose -f docker-compose-dev.yml up -d```
  - this will launch a container, configured for remote debugging and JMX support
  - this will also create two private keys within the container, on the fly, used for testing and development purposes. See 'docker-build/add-ons/local/loginbuddy.sh' for details
  - the private key's subject for 'local.loginbuddy.net' is **CN=local.loginbuddy.net**
  - the private key's subject for 'server.loginbuddy.net' (the 'fake' OpenID Provider) is **CN=server.loginbuddy.net**
  - this will use ports 80 (http), 443 (https), 8000 (debugging), 9010 (jmx)
- Open a browser
  - go to **http://local.loginbuddy.net** and follow the prompts
  - the following screen will display an image saying 'fake' which is the demo provider. Just click it ...
  - the demo takes your through the (simulated) typical authentication/ authorization flow
  - the response at the end is completely fake but it represents the type of content that can be expected 

That's it! In a real life scenario the 'fake' image would be replaced by images of real providers!

## Configuring 'real' OpenID Providers

Loginbuddy is able to communicate with any OpenID Provider (OP). The only requirements are these:

- you need to register loginbuddy as an OAuth client at desired providers
- use **https://local.loginbuddy.net/callback** as redirect_uri (reply_url) to make your life simple, at least during your first steps with loginbuddy

Once registered, you only need to add a JSON based configuration as shown below:

1. **loginbuddy**: this is the root key
2. **clients**: this is an array of your clients (applications) that may use loginbuddy. Each client has a 'client_id', 'client_uri' and a 'redirect_uri'
3. **providers**: an array of OpenID Providers (OP)

The document looks like this:
```
{
	"loginbuddy": {
		"clients": [{
			"client_id": "...",
			"client_uri": "...",
			"redirect_uri": "..."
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
		}]
	}
}
```
 
The required configuration is simpler if the target system supports [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)

The overview below displays the JSON configuration keys within 'providers'. Depending on the support for OpenID Connect Discovery some keys may not be required:

- X: required
- O: optional
- ---: Not applicable

| keys                     | w/ OpenID Discovery | w/o OpenID Discovery   | Note  |
| ------------------------ |:-------------------:| :--------------------: | --- |
| provider                 | X                   | X                      | Loginbuddy uses this value (i.e. 'google') to identify the desired provider |
| issuer                   | X                   | X                      | This must be optained from the OP|
| client_id                | X                   | X                      | This must be obtained from the OP|
| client_secret            | X                   | X                      | This must be obtained from the OP. Loginbuddy is a 'confidential' client and presents the client_secret when exchanging the 'code' for a token |
| redirect_uri             | X                   | X                      | This must point to loginbuddy, e.g.: 'https://local.loginbuddy.net/callback'. The OP will send all responses to this API |
| openid_configuration_uri | X                   | ---                    | Loginbuddy uses this absolute URI instead of concatenating {issuer}/.well-known/openid-configuration | 
| response_type            | O                   | O                      | Loginbuddy always uses 'code'. Any configuration here is ignored and meant for future purposes only. For those reasons this is optional |
| scope                    | O                   | O                      | In most cases this will be 'openid profile email'. This is also the default if it is left empty |
| authorization_endpoint   | ---                 | X                      | An absolute URI of the authorization endpoint |
| token_endpoint           | ---                 | X                      | An absolute URI of the token endpoint |
| userinfo_endpoint        | ---                 | X                      | An absolute URI of the userinfo endpoint |
| jwks_uri                 | ---                 | X                      | An absolute URI of the jwks_uri for id_token (JWT) validations |

Once this configuration document has been created, place it at **web/config/config.json**. 

In addition a **.png** image has to be provided. Loginbuddy will always search for a provider image by concatenating two 
values: **{config.json.PROVIDER}.{png}**. Place the image here: **web/images**.

### Configuration - security manager

As I mentioned above, the security manager makes the life a little more difficult. Open this file:

- **docker-build/add-ons/server/catalina.policy**

Search for **[Loginbuddy]**. The section below that label requires additional entries if new providers are used. Simply add a 
SocketPermission as done already in that section. If you try it without, you will see how the container fails to connect.
**TIP:** Find out what the hostnames are when loginbuddy connects to **{config.json.TOKEN_ENDPOINT}, {config.json.USERINFO_ENDPOINT}, {config.json.JWKS_ENDPOINT}** 

With that, **Rebuilt loginbuddy as shown above** and give it a try!

### Debugging

If you are using IntelliJ, create a Tomcat Debug configuration like this:

```
Run Configurations .... Tomcat Remote ... Debug:
-agentlib:jdwp=transport=dt_socket,address=8000,suspend=n,server=y
```

Here are the images:

[IntelliJ - Debug Configuration - 01:](doc/intellij_debug_config.png)

[IntelliJ - Debug Configuration - 02:](doc/intellij_debug_config_2.png)

After you have launched the container, click the **Debug** button in IntelliJ's UI. You will now be connected and are able to 
debug any code found in **src/main/***.

### JMX

Jconsole can be used to connect to loginbuddy and inspect the JVM:

```jsonsole local.loginbuddy.net:9010```

## Building clients (applications) that connect to Loginbuddy

**IMPORTANT:** Use the example browser client at **http://local.loginbuddy.net** to try out your configurations with your desired providers. 
This gives you and idea how loginbuddy works without having to write a single line of code! Once you have done that, get going, it is easy!

Loginbuddy is an API based solution which means no special libraries are required.

Loginbuddy provides exactly one API to initialize the flow. This must be called via a redirect (302) using a browser, the response is HTML:

**Request**

- URL: /providers
- Method: POST/ GET
- Content-Type: application-x-www-form-urlencoded
- Parameters:
  * *client_id*: this must match one of the values configured in **config.json[loginbuddy.clients]**
  * *redirect_uri*: this must be configured for the matching client_id value configured in **config.json[loginbuddy.clients]**
  * *state*: a state value, opaque to loginbuddy but used for session handling
  * *provider* (optional): if provided, it must match one of the values configured at **config.json[loginbuddy.providers]**. If 
  this value is provided loginbuddy will skip the **provider-selection-screen**.
  * *code_challenge* and *code_challenge_method* to leverage PKCE (optional). **NOTE:** only 'code_challenge_method=S256' is supported!

**OAuth dance between loginbuddy, resource_owner and OpenID Provider**

- there is nothing your application has to do. Just sit and wait

**Response** to your redirect_uri of your application, after the login process has finished

- *code*: Loginbuddy issues a code, similar to the Oauth authorization_code

**Request**

- URL: /exchange
- Method: POST/ GET
- Content-Type: application/x-www-form-urlencoded
- Parameters:
  * *code*: This parameter contains the issued code that was received via the redirect_uri
  * *code_verifier*: This is required if the initial flow was initiated leveraging PKCE
  
**Response**

- a JSON message that contains all details about this session. It looks similar to the JSON message below
- the key *data* contains values returned by the provider, the rest was created and added by Loginbuddy

```
{
	"aud": "a_client_id",
	"data": {
		"id_token_payload": {
			"id_token": "payload"
		},
		"provider": "server_loginbuddy",
		"id_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJoZWxsbyI6ImxvZ2luYnVkZHkifQ.z9r5WoqNycrF7YLOZTZpMarwUeTopU1UZzRAU7beFTc",
		"userinfo": {
			"sub": "0u0bHK4P8RBLCjPc7Gde4yeT78",
			"email_verified": true,
			"name": "Login Buddy",
			"given_name": "Login",
			"family_name": "Buddy",
			"email": "test@example.com"
		}
	},
	"iss": "https:\/\/latest.loginbuddy.net",
	"iat": 1544084018,
	"nonce": "a_nonce_value"
}
```

That's all!