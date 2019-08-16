# Loginbuddy as sidecar

Loginbuddy can be used as stand-alone OpenID Connect proxy but also as part of an application. In this sidecar scenario 
loginbuddy runs as a container on the same host as the web application and is only accessible from localhost and only via 
a dedicated port (444).

This has several advantages:
- loginbuddy is completely transparent to to clients of the web application
- loginbuddy does not need a public SSL certificate but a self-signed which gets imported by the web application
- the web application does not need to 'talk' oauth or OpenID Connect
- the web application only needs to connect to loginbuddy and not to external servers
- the web application only needs to delegate an authorization_url to the provider and the code-response from the provider back to loginbuddy. Loginbuddy produces a JSON response message that contains issued token, id_token payload, userinfo payload after executing the OAuth/ OpenID Connect protocol

The setup looks something like this:

![alt Loginbuddy-sidecar](doc/sidecar_01.png)

## Configuration

Loginbuddy sidecar has its own Dockerfile. It has a **server.xml** file which has only one connector via port 444 called loginbuddy-sidecar. 
Its entrypoint script produces a private key called **loginbuddy_sidecar.p12**.