# FAQ

Some more technical details, example and other answers.

## How are provider configurations and provider templates processed?

- load config.json
- load configTemplate.json
- for each provider in config.json that references a template the template values are overwritten with values found in config.json
- each provider in config.json that does not reference a template is used as configured
- apply default values (i.e.: scope=openid email profile, pkce=true)
- if a provider configuration references an unknown or invalid template an exception is thrown. Loginbuddy also produces a 'SEVERE' log message 

## Example configurations and responses

### config.json

- public client
    - with provider restrictions
- confidential client
    - without provider restrictions
    - on_behalf_of to have Loginbuddy re-sign the issued id_token
- provider without support for OpenID Connect Discovery
- provider with support for OpenID Connect Discovery
- provider with mappings

        {
            "clients": [{
                    "client_id": "clientIdForTestingPurposes",
                    "client_type": "public",
                    "client_uri": "https://democlient.loginbuddy.net",
                    "redirect_uris": ["https://democlient.loginbuddy.net/callback","https://local.soapui.com/redirect"],
                    "providers": ["server_loginbuddy", "google"]
                },
                {
                    "client_id": "clientIdForTestingPurposesConfidential",
                    "client_secret": "myFancyAndSecureClientSecret",
                    "client_type": "confidential",
                    "client_uri": "https://democlient.loginbuddy.net",
                    "redirect_uris": ["https://democlient.loginbuddy.net/callback"],
                    "accept_dynamic_providers": true,
                    "signed_response_alg": "RS256",
                    "on_behalf_of":[{"token_type": "id_token"}]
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
                },
                {
                  "provider": "linkedin",
                  "issuer": "https://www.linkedin.com",
                  "client_id": "",
                  "client_secret": "",
                  "authorization_endpoint": "https://www.linkedin.com/oauth/v2/authorization",
                  "token_endpoint": "https://www.linkedin.com/oauth/v2/accessToken",
                  "userinfo_endpoint": "https://api.linkedin.com/v2/me?projection=(id,localizedFirstName,localizedLastName,profilePicture(displayImage~:playableStreams))",
                  "response_type": "code",
                  "scope": "r_liteprofile r_emailaddress",
                  "redirect_uri": "https://local.loginbuddy.net/callback",
                  "pkce": false,
                  "mappings": {
                    "sub": "$.details_provider.userinfo.id",
                    "given_name": "$.details_provider.userinfo.localizedFirstName",
                    "family_name": "$.details_provider.userinfo.localizedLastName",
                    "picture": "$.details_provider.userinfo.profilePicture.displayImage~.elements[0].identifiers[0].identifier",
                    "email": {
                      "resource": "https://api.linkedin.com/v2/emailAddress?q=members&projection=(elements*(handle~))",
                      "resource_type": "protected",
                      "mapping_rule": "$.elements[0].handle~.emailAddress"
                    },
                    "email_verified": "asis:true",
                    "provider": "$.details_provider.provider"
                  }
                }
            ]
        }

### discovery.json

- Not all keys are listed in this example. Check {loginbuddy}/apitest/docker/discovery.json for a complete example.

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
          "signing_alg_values_supported": ["RS256", "ES256"],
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

### Loginbuddys response - an example

```
{
    "access_token": "provider-access-token",
    "refresh_token": "provider-refresh-token",
    "scope": "provider-granted-scope",
    "expires_in": 3600,
    "token_type": "Bearer",
    "id_token": "provider-id-token",  // signed by Loginbuddy if 'on_behalf_of' was configured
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