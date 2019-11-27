# Latest and Greatest!

This is a list of added features over time. The newest ones are at the top!

**Note:** in these early stages of Loginbuddy breaking changes are part of the game. The changes may be found in the behaviour or the required configurations. 
However, this page notes what these changes are and the document *Breaking Changes* gives advise on how to merge code/ configurations!

### November 2019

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

### October 2019

#### feature/siwa

Loginbuddy is now prepared to support *Sign In With Apple*. There is not really something special required but a config.json example is now available. In addition,
 the parameter *response_mode* is now supported.

#### feature/properties

As of now Loginbuddy uses a properties file to configure values such as authorization_code lifetime. This should make it easier to configure it 
for different use cases.

### September 2019

#### Proxy /userinfo

Clients can now call Loginbuddys /userinfo endpoint to proxy a call to the provider that has issued the access_token. The /userinfo result is given to the 
client anyways. But, if it is an existing client, it may be implemented to receive an access_token and make the /userinfo call directly after that. 
This will now still work with no changes on the client.

#### [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)

This specification is now supported in two variations:

- Registered at design time
  - if your desired OpenID Provider supports dynamic registration you do not need to pre-register Loginbuddy. Loginbuddy will register at runtime and use its received client credentials
- Registered at runtime (magic word: SelfIssued!)
  - a user is not happy with the limited list of OpenID Providers presented to him. This user can now drop-in a OpenID Configuration URL and Loginbuddy will register dynamically without having prior knowledge about that provider