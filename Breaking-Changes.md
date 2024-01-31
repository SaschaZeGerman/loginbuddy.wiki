# Breaking changes

Loginbuddy sometimes needs to be enhanced in a way where changes break existing behaviour. This may be a function or a configuration. This document keeps track 
of what these changes are and advises on how to adopt these changes. The headlines are also found within the document *Latest and Greatest* when newest enhancements are listed.

## January 2023

### feature/dpop-outbound

- a few refactoring tasks have been done that may require code changes:
- default scope for cases where an OpenID discovery endpoint was configured:
  - if scope was not specified in the provider configuration, the default used by Loginbuddy was **openid**
  - if scope was not specified but an OpenID discovery endpoint is specified Loginbuddy will select these (if available) from the OPs list of supported scopes (*scopes_supported*): *openid, email, profile* 
- The classes *Meta*, *DynamicProviderRegistrationException* were moved to *net.loginbuddy.common*
- The helper method *loadTrustedServers()* moved to *CertificateManager()*
- Providers that were registered at runtime by a user will now be persisted in *Loginbuddy.STORAGE*

### feature/refreshToken

- the usage of the request parameter *obfuscate_token* will now return an encrypted value rather that just a random string with 8 characters
- to compensate for this: only relevant if the receiving client is validating the length of the received (obfuscated) access_token and refresh_token. Update the clients expectation if necessary

- in order to use the parameter *obfuscate_token* the script `sh initialize-dev-obfuscation-secret.sh` needs to be executed
- if not done, obfuscated (encrypted) values will be encrypted using a random secret after restarting Loginbuddy and therefore encrypted values cannot be decrypted

- if the sidecar container was used, refer to this image instead:
  - **image: saschazegerman/loginbuddy-sidecar:latest** to **image: saschazegerman/loginbuddy:latest**
  - if you want to continue working with the sidcar, checkout the tag: **v0.5.0-sidecar**

## February 2023

### feature/par-outbound

- Loginbuddy now supports inbound PAR in its latest version. This requires to include **request_uri** AND **client_id** when sending a request to /authorize
- This was not the case in earlier versions of the spec. but is now required
- to fix this: after receiving the **request_uri** and when redirecting the user to **/authorize**, include **client_id** as well

## January 2023

### feature/cluster

- if you are not coding in Loginbuddy, ignore this note
- any method that used a String as algorithm in its signature, now uses *JwsAlgorithm* which got introduced and is an enum
- instead of **RS256** or **ES256** use **JwsAlgorithm.RS256** or **JwsAlgorithm.ES256**
- wherever a string with an unknown alg value was used, use **JwsAlgorithm.findMatchingAlg(String)** which defaults to **RS256** if an unsupported algorithm is given

## November 2022

### refactor/test

- in order to run tests and try out the samples, developers now have to clone and build the appropriate repositories
- the samples can be launche as they are, but if previous configuration with external OIDC providers have been used, they need to update the redirect_uri values
- for any instance of Loginbuddy used with 'real' application, nothing changes

## October 2022

### feature/clientconfig

- confidential clients now need to have a configured client secret within the configuration. The config.json validation will fail otherwise
  - to fix this, add a client_secret to each configured confidential client in `config.json`
- if an unknown provider template is referenced, Loginbuddy now throws an exception
  - this should be ok since the configuration is now completely processed on startup and can be tested easily
- The class **net.loginbuddy.config.loginbuddy.Providers** now returns *mappings* as *JSONObject* instead of *JsonNode*
  - this should have little impact

## January 2022

### feature/jwt-update

#### on_behalf_of

The newly introduced client configuration key **on_behlaf_of** got extended. It is now array of objects and for each the signing algorithm can be configured. 

If this was used as part of a client configuration, please update it as such:

- **before:** `"on_behalf_of": ["id_token"]`
- **after:** `"on_behalf_of": [{"token_type": "id_token"]` or `"on_behalf_of": [{"token_type": "id_token", "alg": "RS256"]` // ES256 may be used, defaults to RS256

#### removal of methods

The class **net.loginbuddy.common/util.Jwt.java** lost deprecated methods and does not support HS256 based anymore.   

### Upgrading Loginbuddy

If you want to use the **latest** images that now use jdk11 please update your existing docker tag names like this:

|from|to|
|----|---|
|saschazegerman/loginbuddy:latest-demo|saschazegerman/loginbuddy-demo:latest|
|saschazegerman/loginbuddy:latest-sidecar|saschazegerman/loginbuddy-sidecar:latest|
|saschazegerman/loginbuddy:latest-oidcdr|saschazegerman/loginbuddy-oidcdr:latest|

To keep on working with jdk8 versions use these images: 

- saschazegerman/loginbuddy:jdk8
- saschazegerman/loginbuddy:jdk8-demo
- saschazegerman/loginbuddy:jdk8-sidecar
- saschazegerman/loginbuddy:jdk8-oidcdr

**Note:** There are no feature updates so there is no change in behaviour!

## May 2020

### feature/sidecar-optional-ssl

These changes are relevant if you have been developing code of Loginbuddy

- the configuration classes that were introduced are now in their own module. With that they can be accessed as such:
  - instead of **net.loginbuddy.service.config.{type}** use **net.loginbuddy.config.{type}**
- Loginbuddy scopes and access token have been relocated to that same module
  - instead of **net.loginbuddy.service.management** some of those classes are now at **net.loginbuddy.config.management** and **net.loginbuddy.config.scope**
- the class handling initial authorization requests has been moved also:
  - instead of **net.loginbuddy.service.util.HeadOfInitialize.java** use **net.loginbuddy.config.HeadOfInitialize.java**

Sorry for the inconvenience, but the goal is to build Loginbuddy so that modularization and separation of concerns are provided.

### feature/config-update

These changes are relevant if you have been using Loginbuddy:

- **config.json** // listed FYI, but still a major change
  - the main client and provider configuration file has changed. The root key (loginbuddy) has been removed
  - the structure now adheres to `{"clients":[{...}], "providers": [{...}]}`
  - to match this format remove "loginbuddy" from your configuration "config.json"
  - **NOTE:** the existing *config.json* files are still supported, but migrate them when you get to it!

These changes are relevant if you have been developing code of Loginbuddy:

- Configuration classes have been reorganized:
  - all classes are located in **net.loginbuddy.service.config.{type}**
  - to access the **discovery** document use **DiscoveryUtil.UTIL.{method}**
  - to access **properties** use **PropertiesUtil.UTIL.{method}**
  - to access **clients** use **LoginbuddyUtil.UTIL.getLoginbuddy().getClients().{method}**
  - to access **clients** use **LoginbuddyUtil.UTIL.getLoginbuddy().getPoviders().{method}**

### maintenance/jwt

These changes are relevant if you have been developing code of Loginbuddy: 

- **net.loginbuddy.common.util.Jwt**
  - error messages have changed. If you depend on certain error text messages to be returned please review your implementation
  - compare the unit test for JWT to find the differences (net.loginbuddy.common.util.testJwt)
  - method 'validateJwt' has been deprecated in favour for 'validateIdToken'

### feature/config

These changes are relevant if you have been developing code of Loginbuddy:

- **net.loginbuddy.common.util.Jwt**
  - this is now an enumeration
  - replace usages of *new Jwt()* with *Jwt.DEFAULT*
- **net.loginbuddy.service.config.LoginbuddyConfig**
  - this is now an enumeration
  - replace *LoginbuddyConfig.getInstance()* with *LoginbuddyConfig.CONFIGS*
- **net.loginbuddy.common.config.Constants.BEARER**
  - the text value changed from 'Bearer ' to 'Bearer'
  - where it was referenced, add the now missing space character (' ') manually

### November 2019

### feature/mapping

To ignore changes:
 
- Open all files named **docker-compose....yml**:
  - update the referenced image labels from **:latest** to **:0.3.0**
  - updates will not be picked up after a restart of the docker containers

To adopt the changes:
 
- Open all files named **config.json** and search for **mappings**. Here are updates needed for these providers:
- **github**
  - **"sub":"id"** to **"sub":"$.details_provider.userinfo.id"** 
  - **"name":"name"** to **"name":"$.details_provider.userinfo.name"** 
  - **"given_name":"name[0]"** to **"given_name":"$.details_provider.userinfo.name:[0]"** 
  - **"family_name":"name[1]"** to **"family_name":"$.details_provider.userinfo.name:[1]"** 
  - **"email":"login"** to **"email":"$.details_provider.userinfo.login"**
  - **"provider":"asis:github"** to **"provider":"$.details_provider.provider"**
- **linkedin**
  - **"sub":"$.id"** to **"sub":"$.details_provider.userinfo.id"** 
  - **"given_name":"$.localizedFirstName"** to **"given_name":"$.details_provider.userinfo.localizedFirstName"** 
  - **"family_name":"$.localizedLastName"** to **"family_name":"$.details_provider.userinfo.localizedLastName"** 
  - **"picture":"$.profilePicture.displayImage~.elements[0].identifiers[0].identifier"** to **"picture":"$.details_provider.userinfo.profilePicture.displayImage~.elements[0].identifiers[0].identifier"**
  - **"provider":"asis:loginbuddy"** to **"provider":"$.details_provider.provider"**
- **apple**
  - **"sub":"$.sub"** to **"sub":"$.details_provider.id_token_payload.sub"** 
- **self-issued**
  - **"sub":"$.sub"** to **"sub":"$.details_provider.id_token_payload.sub"**  

### feature/selfissued-enhancement

To ignore changes:
 
- Open all files named **docker-compose....yml**:
  - update the references image labels from **:latest** to **:0.3.0**
  
To adopt the changes:
 
- Open all files named **docker-compose....yml**
  - search for and replace environment variables **SUPPORT_SELFISSUED** with **SUPPORT_OIDCDR**
  - search for and replace service names **loginbuddy-selfissued** to **loginbuddy-oidcdr**
- Open all files named **permissions.policy**
  - search for and replace socket permissions **loginbuddy-selfissued** to **loginbuddy-oidcdr**