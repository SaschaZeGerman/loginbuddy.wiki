# Latest and Greatest!

This is a list of added features over time. The newest ones are at the top!

**Note:** From time to time there may be breaking changes. The changes may be found in the behaviour or the required configurations. 
However, this page notes what these changes are and the document *Breaking Changes* gives advice on how to merge code/ configurations!

## Nov 2024

### feature/docker-intel

- Add Dockerfiles to build amd64 based images
- Updated Makefile to explicitly build those amd64 based images

## May 2024

### feature/rar

- Loginbuddy will now forward the authorization parameter **authorization_details** to providers
- Loginbuddy will check if the given value is in JSON format but no other validations

## January 2024

### feature/dpop-outbound

- Loginbuddy now supports DPoP for outbound connections (RFC 9449)
- If OPs support signing algorithms RS256 or ES256 (*dpop_signing_alg_values_supported*) Loginbuddy will automatically use DPoP
- With this update a few changes had to be applied, see [Breaking Changes](https://github.com/SaschaZeGerman/loginbuddy/wiki/Breaking-Changes) for details

### refactor/token

- **loginbuddy-sidecar** features are now supported in the default **service** container
- the module of **loginbuddy-sidecar** got removed. If you need it, find it in the tag *v0.5.0-sidecar*
  - to use the service container as a sidecar, simply update your compose file from **image: saschazegerman/loginbuddy-sidecar:latest** to **image: saschazegerman/loginbuddy:latest**
  - everything continues to work
- See [Breaking Changes](https://github.com/SaschaZeGerman/loginbuddy/wiki/Breaking-Changes) for details

## December 2023

### feature/refreshToken

- Loginbuddy now supports grant_type refresh_token
- Loginbuddy uses the originally issued refresh_token and basically proxies the request
- see [Protocols and APIs](https://github.com/SaschaZeGerman/loginbuddy/wiki/Protocols-and-APIs) for details

### feature/spotify

- Added a configuration template for Spotify
- Use spotify by just setting your Spotify client_id, client_secret and redirect_uri. All other values are ready to go

## August 2023

### bug/xstate

- loginbuddy-sidecar did not include the header **x-state** when users cancelled the authentication/authorization flow
- the loginbuddy-samples project was updated to fix references to development keystores

## February 2023

### feature/par-outbound

- Added support for PAR outbound requests
  - if the OpenID Discovery document includes a PAR endpoint, Loginbuddy will use that. It falls back to an *ordinary* code flow if that fails
- Updated inbound PAR support
- Loginbuddy now verifies that a provider can only be used if it is configured for the used client
  - this was always enforced, however, there was an open TODO item in a later step in the flow where it was missing
- see [Breaking Changes](https://github.com/SaschaZeGerman/loginbuddy/wiki/Breaking-Changes) for required updates

## January 2023

### feature/cluster

- Loginbuddy can now be used behind a loadbalancer and be configured to use Hazelcast as storage engine
- See the [Loginbuddy-Samples](https://github.com/SaschaZeGerman/loginbuddy-samples) project for setup instructions
- The class **net.loginbuddy.common.util.Jwt** has been updated, please see [Breaking Changes](https://github.com/SaschaZeGerman/loginbuddy/wiki/Breaking-Changes)

### Health checks

- Loginbuddy now has two health checks: *liveness*, *health*
- Find more information at [Protocols and APIs - Health Checks](https://github.com/SaschaZeGerman/loginbuddy/wiki/Protocols-and-APIs)

### maintenance

- no more file based loggers (only console output), only console (except access_logger)
  - more info at [Configuration - Logging](https://github.com/SaschaZeGerman/loginbuddy/wiki/Configuration)
- moved config files to reflect their location within tomcat
- updated list of jar to be ignored at startup to remove *TLD* warning
- Fixed the failing usage of *scope=management* with Loginbuddys management API

## December 2022

### No java and maven required to build Loginbuddy

- Loginbuddy now has an option to be built without having to install java and / or maven
- Simply run `make build_all_non_dev` and it will create a docker image that includes java and maven
- This is useful for someone who wants to build it once or twice but does not want to go through the hassle of installing the correct java version (11) and maven

### feature/importSelfSigned

- Loginbuddy now has the environment variable *SSL_TRUSTED_SERVER* which takes a comma separated list of *server:port* values
- Loginbuddy attempts to connect to those servers and add their SSL Certs as trusted certificates
- This is useful during development cycles since Loginbuddy does not communicate with those servers otherwise
- See **[Deployment](Deployment) for more details

## November 2022

### refactor/test

- Loginbuddy API tests and all its components are now moved to [loginbuddy-test](https://github.com/SaschaZeGerman/loginbuddy-test), a separate repository
- Loginbuddy samples and all its components are now moved to [loginbuddy-samples](https://github.com/SaschaZeGerman/loginbuddy-samples), a separate repository

## October 2022

### feature/clientconfig

- more fields such as client_name can now be configured per client
- `redirect_uri` as client configuration value got replaced with `redirect_uris` which is an array rather than a comma seperated string of different values
  - existing configurations are still supported and do not need to be updated yet
- Loginbuddy now maintains an extended ObjectMapper class to enable better configuration validations
  - wherever `new ObjectMapper().readValue(value, Loginbuddy.class)` was used it can be replaced with `new LoginbuddyObjectMapper().readLoginbuddy(value)`
- confidential clients now require a client secret. This was documented but is now enforced at configuration level, not only during authorization request processing
  - Please visit: **[Breaking Changes](Breaking-Changes)**
- provider configurations are now processed on startup, including dynamic registrations
- the classes **Providers** and **Clients** now have a *_meta* tag which includes an array of status
  - if an error during the deserialization occurs it is captured within that list of status
  - if *.getMeta().getStatus().size() == 0*, then all is good

## March 2022

### bug/prompt

- a few request parameters (prompt, id_token_hint, login_hint) were not URLEncoded in the generated authorizationUrl

## February 2022

### feature/demoupdate

- Loginbuddys response is now presented as pretty JSON in the demo web app UI
- updated **[Quick-Start](Quick-Start)** documentation

## January 2022

### feature/jwt-update

- Loginbuddy can now validate JWT issued with ES256
- Loginbuddy can now issue JWT using ES256; the JWKS endpoint contains two public JWK (RSA256, ES256)
- the client configuration **signed_response_alg** can now be set to **ES256**
- the re-signing key **on_behalf_of** of the client configuration can now be configured to choose the desired algorithm
  - if you have used **on_behalf_of** please visit: **[Breaking Changes](Breaking-Changes)**

#### bug/obfuscate-sidecar

- the sidecar module did not respect the parameter *obfuscate_token* which is now fixed

#### bug/idtoken-null

- if no id_token is issued, Loginbuddy and Loginbuddy-Sidecar create a null pointer exception and flows fail
- fixed in both modules

### feature/http

- Some browsers do not accept self-signed certificates with SSL. This update allows to run the demosetup with http instead of https
- This is only valid for the demosetup, not Loginbuddy in general
- See the **[Quick Start - Using http](Quick-Start)** for details

### feature/onbehalfof

- Some clients may get validation errors if Loginbuddy is configured as provider but id_token are issued by different providers as selected by a user
- Loginbuddy clients can now be configured to request that OpenID provider issued id_token are re-signed by Loginbuddy
- Loginbuddy will include the claim **on_behalf_of** with original values
- Please see **[Client Configuration](Configuration)** for details

### feature/jdk11 (Upgrading Loginbuddy)

This version has no feature changes but necessary code changes to accommodate requirements for using upgraded libraries.

However, I used this opportunity to change the images tagging structure. Other than that, everything should work as before.

- upgrade to jdk11
- upgrade to tomcat:jdk11
- upgrade of maven dependencies
- move from javax.servlet to jakarta.servlet
- tagged current master as *jdk8*
- tagged images as **saschazegerman/loginbuddy:jdk8**
- changes docker images tags from \<loginbuddy\>:\<tag-module\> to \<loginbuddy-module:tag\>
  - e.g.: before: **saschazegerman/loginbuddy:latest-sidecar**, now: **saschazegerman/loginbuddy-sidecar:latest**
  - this results of loginbuddy images being deployed to their own repositories but it somehow feels to be better this way
- executed build and launch on Apple M1
  - may require an upgrade to latest Docker Desktop

To keep on using the current, jdk8 version, please see **[Breaking Changes](Breaking-Changes)**

## September 2021

### bug/userinfo

- userinfo was not able to handle 'Authorization: Bearer ... ' and 'access_token=...'
- either or can now be used

### bug/customLoader

- the customer loader code interpreted **null** as a string and logged an error even though no custom loader was used

## June 2021

### feature/runtimeMgmt

- First introduction of a runtime management API
- Use these APIs to change Loginbuddys runtime behaviour
- More info at **[Protocols and APIs](Protocols-and-APIs)** 

## May 2021

### feature/remoteCache

- Loginbuddy now supports Hazelcast as remote cache
- This feature enables Loginbuddy to be restarted without loosing session information
- See [Configuration](Configuration) (Remote Cache) for more details!

## June 2020

### feature/templating

- Loginbuddy now has a list of configurations that can be used as templates
- The docker images **loginbuddy:latest** and **loginbuddy:latest-sidecar** have these templates installed by default
- The same docker images now also have default buttons for these providers
- This update simplifies the provider configurations and makes it less confusing
- See [Configuration](Configuration) (Provider templates) for more details!

- A configuration template for *Amazon* (Login with Amazon) was added

### feature/setter-for-config

- For some reason I left out setter methods for the different configuration in the config module. They have now been added
- This effects the module **net.loginbuddy.config**

## May 2020

### feature/sidecar-optional-ssl

- As of now the loginbuddy-sidecar container accepts http connections instead of requiring https
- This container has no externally exposed ports and is only accessible within the docker network
- loginbuddy-sidcar is now in its own module (net.loginbuddy.sidecar)
- Tests have been restructured
- Loginbuddy 'demoserver' is now also a standalone container, mainly for testing purposes
- The configuration classes, that got introduced recently, are now in their own module 'net.loginbuddy.config'
  - this includes configuration classes, Loginbuddy scopes, and non-API classes of the 'management' package
- The Loginbuddy WIKI now provides code and configuration examples
  - for the moment to demonstrate the usage of loginbuddy-sidecar
- I you have been developing code in Loginbuddy, please visit **[Breaking Changes](Breaking-Changes)**

**TIP:** the latest version that does not include these updates is tagged as *v0.4.20*! A matching image is also available at hub.docker.com.

### feature/config-update

- Loginbuddys main configuration (config.json) has been simplified. The root key *loginbuddy* is not required
- Loginbuddy now has an extended management API which allows for:
  - retrieving and updating client configurations
  - retrieving and updating provider configurations
  - retrieving the discovery configurations
  - retrieving Loginbuddy properties
- Loginbuddy provides a Java interface (Loader) that may be leveraged to configure Loginbuddy via a database or other configuration locations
- More info at **[Protocols and APIs](Protocols-and-APIs)**
- I you have been developing code in Loginbuddy, please visit **[Breaking Changes](Breaking-Changes)**

**TIP:** the latest version that does not include these updates is tagged as *v0.4.00*! A matching image is also available at hub.docker.com.

### maintenance/jwt

- Updated the JWT validation to leverage more features of the jose4j library that is in use
- If you have been coding in Loginbuddy please see 'Breaking-Changes' since error messages have changed

### feature/config

- Management of configurations via an oauth protected API
  - `/management/configuration`
- Loginbuddy can now be configured via an OAuth protected API. This requires a bootstrap client configuration but no configuration of referenced OpenID providers
  - at this time only read operations are supported
- The managed entities include `clients`, `providers`, `properties` (read-only), `discovery` (read-only)
- See *Protocols and APIs* in the section *Management Endpoints* for details
- If you have been coding in Loginbuddy please see 'Breaking-Changes' since a few interfaces have changed

## April 2020

### feature/simulate-registration

- The demoserver now supports OpenID Dynamic Registration. It does not really persist any values but it enables Loginbuddy to go through that flow for demo purposes
- The OpenID provider selection page now has a second *FAKE* provider button which is based on the dynamic registration
- Developers can now see how short a provider configuration can be if the target provider supports that protocol

### feature/private-demand

- The demo setup can now leverage a once created private key (created on-demand). Until now Loginbuddy always generated a private key on the fly. Each time the demo setup got launched, 
developers had to confirm SSL errors when using Loginbuddy through a browser
- Now, the script `sh initialize-dev-environment.sh` or `make initialize_dev` generates a private key and a secret for it. Once this has been executed, the 
demo setup will leverage this private key over and over again. This should simplify the development quite a bit
- To leverage this feature, update Loginbuddy and use the latest `docker-compose-demosetup.yml` file
- **NOTE**: if you have not done so, and if you are developing on a MacBook, open the 'Keychain Access' tool. You may find many \*.loginbuddy.net certificates. Remove them all, as of now hardly any will be added over time! 

## March 2020

### feature/spa-demo

- Added a simple SPA (Single Page App) demo client to the demo client package
- Updated Loginbuddys 'web.xml' to support CORS for /token endpoint using method 'POST'

### feature/oauth-par

- Added support for inbound OAuth Pushed Authorization Requests (PAR) (https://tools.ietf.org/html/draft-ietf-oauth-par-01)
  - refactored a method for client authentication into the new class  *net/loginbuddy/service/server/ClientAuthenticator.java* which is used by /token and /pauthorize
- Added the new endpoint /pauthorize which handles initial PAR requests
- Added 'pushed_authorization_request_endpoint' to the discovery document/ endpoint
- Fixed typos in net/loginbuddy/service/server/Authorize.java

## December 2019

### feature/hidetoken

- A client of loginbuddy can indicate the access_token and refresh_token, issued by a provider, should be returned as obfuscated values
  - This is useful if a client of Loginbuddy should not get its hand onto the real token but the response message needs to be complete
  - The test client now provides a UI where users can check this option. Loginbuddy will use the issued access_token to make a request to the providers /userinfo endpoint, will forget about the token, will not pass it back to the client

### feature/jwks

- Loginbuddy can now be configured to return its response as signed JWT (JWS)
- For validation purposes it provides a JWKS endpoint (/jwks)
- The signed response can be enabled per client:
  - In **config.json** the value 'signed_response_alg' can now be specified
  - if set to 'RS256' Loginbuddys response will be a signed JWT using RS256. For now, other values will be ignored and the response is plain JSON
  - if the response is a signed JWT, the content-type will be set to **application/jwt**
- The demo test client can display this capability
- The demo server now issues its own id_token using this new capability if creating a JWT
  - the demo server now needs permissions to read the environment variable HOSTNAME_LOGINBUDDY_DEMOSERVER
  ```
    // [Loginbuddy_DEMOSERVER]: adding permissions for loginbuddy-demoserver
    grant codeBase "file:${catalina.home}/webapps/demoserver/-" {
        permission java.util.PropertyPermission "org.jose4j.jws.default-allow-none", "read";
        permission java.lang.RuntimePermission "getenv.HOSTNAME_LOGINBUDDY_DEMOSERVER", "read";
    };
  ``` 

## November 2019

### feature/mapping

- Enhanced support for attribute mapping (breaking)
  - attributes of any parts of the provider response can now be the source for mapping values into *details_normalized*
  - see the *Configuration* document for details on mappings
  - this comes with breaking changes for the mapping section in **config.json**
  
*Tip:* continue to use Docker tag 0.3.0 and GitHub tag v0.3.0 to avoid these changes but plan to use them in the future

### feature/selfissued-enhancement

- The environment variable *SUPPORT_SELFISSUED* is now named *SUPPORT_OIDCDR* (breaking)
- Renamed the project module **loginbuddy-selfissued** to **loginbuddy-oidcdr** (oidcdr = OpenID Connect Dynamic Registration)
- Enhanced support for Self-Issued OpenID Providers
- Added support for **response_type=id_token** between Loginbuddy and the OpenID Provider
  - this was mainly required to support Self-Issued providers
- Added the project module **loginbuddy-test** for testing purposes

*Tip:* use Docker tag 0.3.0 and GitHub tag v0.3.0 to avoid these changes but plan to use them in the future

## October 2019

### feature/siwa

Loginbuddy is now prepared to support *Sign In With Apple*. There is not really something special required but a config.json example is now available. In addition,
 the parameter *response_mode* is now supported.

### feature/properties

As of now Loginbuddy uses a properties file to configure values such as authorization_code lifetime. This should make it easier to configure it 
for different use cases.

## September 2019

### Proxy /userinfo

Clients can now call Loginbuddys /userinfo endpoint to proxy a call to the provider that has issued the access_token. The /userinfo result is given to the 
client anyways. But, if it is an existing client, it may be implemented to receive an access_token and make the /userinfo call directly after that. 
This will now still work with no changes on the client.

### [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)

This specification is now supported in two variations:

- Registered at design time
  - if your desired OpenID Provider supports dynamic registration you do not need to pre-register Loginbuddy. Loginbuddy will register at runtime and use its received client credentials
- Registered at runtime (magic word: SelfIssued!)
  - a user is not happy with the limited list of OpenID Providers presented to him. This user can now drop-in a OpenID Configuration URL and Loginbuddy will register dynamically without having prior knowledge about that provider