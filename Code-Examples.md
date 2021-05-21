# Code-Examples

After reading the documentation you may want to know how to get started. To make that easier this document describes code and configuration examples.

For all use cases these requirements are the same:

- register yourself as a developer at OpenID Connect provider(s) that you would like to leverage for social login
- note the given client_id and client_secret, you will need these to configure Loginbuddy

All descriptions below assume that you are using Loginbuddy docker images, you do not want to modify Loginbuddy itself!

To get started, use google as a provider (which is OpenID Connect compliant).

**Remember:** Loginbuddy will not communicate with servers that use self-signed SSL certificates!

## Use case: I already have a web application and want to add support for social login

In this scenario you need to implement little adjustments to your web application only. You do not need to handle oauth at all! Your application only has to make two calls 
to loginbuddy-sidecar:

1. initiate the authorization flow by providing the parameter 'provider' (plus optional ones) to loginbuddy-sidecar
2. forward the callback from the provider to loginbuddy-sidecar

Use this docker image:
- `saschazegerman/loginbuddy:latest-sidecar`

Example code and prepared configuration files can be found when checking out this WIKI. As a quick example, select the files below:

- **java-code**: [SidecarClient.java](Templates/sidecar/SidecarClient.java)
- **config.json**: [config.json](Templates/sidecar/config.json)

When configuring *config.json* remember:
- *client_id*, *client_secret* as given by the provider
- *redirect_uri* as registered at the provider. That url receives responses of the provider. Your application should receive the response and forward it to loginbuddy-sidecar as-is!

The example 'docker-compose' file gives an idea how to use the image.

## Use case: I need an OAuth/ OpenID Connect proxy connecting my client with a provider

In this use case you have got a web application or single page app and want to support social login. You may even have more than one client. To implement this scenario the suggestions is to use a standalone deployment of Loginbuddy.

From your applications point of view Loginbuddy acts as an OAuth/ OpenID Connect server but handles connections to other configured providers. Your application has to:
- create the authorization request
- handle the authorization code response
- has to implement a token exchange request
- configure a valid SSL certificate for Loginbuddy (if run on the internet)

Although this may sound a lot, you only have to implement this to communicate with Loginbuddy and not for multiple providers! 

- use this docker image: `saschazegerman/loginbuddy:latest`

... details are coming ... for the moment, please check the demosetup!