# Quick Start

To get going fast, make sure Docker and Docker-Compose are supported on your development machine. These instructions have been used on a MacBook, so, 
adjustments for Windows machines may be required.

## Launch the demo setup (includes support for SelfIssued OpenID providers)

The demosetup includes a democlient and a demoserver. To get it up and running do this:

- update your local hosts file, add hostnames:
  - 127.0.0.1 democlient.loginbuddy.net demoserver.loginbuddy.net local.loginbuddy.net
- copy the below content into a file that you name **docker-compose.yml**:
  - be sure to preserve the format, yaml is very picky!

        version: '3.4'
        services:
          loginbuddy-demosetup:
            image: saschazegerman/loginbuddy:latest-demo
            restart: always
            ports:
              - "80:80"
              - "443:443"
            environment:
              - "SUPPORT_SELFISSUED=true"
          loginbuddy-selfissued:
            image: saschazegerman/loginbuddy:latest-selfissued
            restart: always

- in a terminal, cd into the directory where you have created the docker-compose.yml file and run this command:
  - docker-compose up
  - this will use ports 80 and 443
- open a browser:
  - https://democlient.loginbuddy.net
  - you will have to confirm SSL warnings. Loginbuddy produces self-signed certs on the fly since it only support HTTPS

When following the screens, at some point you can choose the **FAKE** provider. But, instead, you can use your own, too! Simply provide your OpenID provider issuer.

When everything went well, you will get to a (still small) screen that displays the result Loginbuddy has received (and produced).

To use Loginbuddy as part of your own application, please refer to **Deployment**, **Development** and ***Configuration** in this WIKI.

## A new OpenID Provider

This is the short version of the **Configuration** document. Here you go:

- Create a developer account at your target OpenID Provider (try google for a start)
- Register an OAuth application using these details:
  - **redirect_uri:** *https://local.loginbuddy.net/callback*
- Note these values:
   - **client_id**
   - **client_secret**
- Open this file:
  -  ./docker-build/add-ons/demosetup/**config.json**
  - search for the **google** section and configure the **client_id** and **client_secret**
- Open this file:
  -  ./docker-build/add-ons/demosetup/**permissions.policy**
  - Uncomment these lines:
    -     permission java.net.SocketPermission "accounts.google.com", "connect,resolve";
          permission java.net.SocketPermission "oauth2.googleapis.com", "connect,resolve";
          permission java.net.SocketPermission "openidconnect.googleapis.com", "connect,resolve";
          permission java.net.SocketPermission "www.googleapis.com", "connect,resolve";
- run ```mvn clean install```
- run ```make build_all```
- run ```make docker_run_demo```
- add this line to your hosts file:
  - **127.0.0.1 local.loginbuddy.net democlient.loginbuddy.net demoserver.loginbuddy.net**
- Open a browser at **https://democlient.loginbuddy.net**
- Click **Democlient**
- Click **Submit**
- Select **google** (it has no logo but shows the text)

In the final screen, copy the received content and paste it into a JSON capable editor (i.e. https://jsonlint.com). You will 
see what data was received and created. That document would be send to your application!

For more info, look into the [Configuration](Configuration) document.