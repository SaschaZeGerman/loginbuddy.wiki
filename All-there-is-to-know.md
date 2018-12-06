# Welcome to the loginbuddy wiki!

## How it's implemented

Loginbuddy is a simple java web application running in tomcat. The Docker image is based on tomcat:alpine. The Dockerfile shows all details.

It uses no database, only an internal cache. It runs with a security manager (this makes life a little more complicated, but hey, 
it would be too easy otherwise)! All default tomcat applications are removed, only loginbuddy is installed.

When loginbuddy communicates with an OpenID Provider it always uses **response_type=code** with **PKCE (RFC 7636)**. It produces a 
random **nonce** and **state** value, it validates received **id_token (JWT)**. Loginbuddy always returns the received 
id_token but also the response of a call to **/userinfo** to your application. It does **NOT** expose or persist or cache received access_token or 
refresh_token. Once responses are returned to your application, loginbuddy remembers nothing ... .

Loginbuddy only communicates with OpenID Providers using **TLS/SSL**.

Loginbuddy itself can be configured easily to use a certificate signed by **Let's Encrypt**. This allows you to run loginbuddy 
in public with no TLS/SSL issues!

With that, it follows best practices for OAuth and OpenID Connect.