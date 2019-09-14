# Quick Start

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