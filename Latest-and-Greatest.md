# Latest and Greatest!

This is a list of added features over time. The newest ones are at the top!

### September 2019

#### [OpenID Connect Dynamic Registration](https://openid.net/specs/openid-connect-registration-1_0.html)

This specification is now supported in two variations:

- Registered at design time
  - if your desired OpenID Provider supports dynamic registration you do not need to pre-register Loginbuddy. Loginbuddy will register at runtime and use its received client credentials
- Registered at runtime
  - a user is not happy with the limited list of OpenID Providers presented to him. This user can now drop-in a OpenID Configuration URL and Loginbuddy will register dynamically without having prior knowledge about that provider