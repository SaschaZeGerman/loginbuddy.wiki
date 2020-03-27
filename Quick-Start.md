# Quick Start

To get going fast, make sure Docker and Docker-Compose are supported on your development machine. These instructions have been used on a MacBook, so, 
adjustments for Windows machines may be required.

## Launch the demo setup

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
              - "SUPPORT_OIDCDR=true"
          loginbuddy-oidcdr:
            image: saschazegerman/loginbuddy:latest-oidcdr
            restart: always

- in a terminal, cd into the directory where you have created the docker-compose.yml file and run this command:
  - docker-compose up
  - this will use ports 80 and 443
- open a browser:
  - https://democlient.loginbuddy.net
  - you will have to confirm SSL warnings. Loginbuddy produces self-signed certificates on the fly since it only supports HTTPS

When following the screens, at some point you can choose the **FAKE** provider. But, instead, you can use your own by leveraging OpenID Connect Dynamic Registration.

When everything went well, you will get to a page that contains a small window that displays the data that Loginbuddy has received from the OpenID Provider.

It also contains data that Loginbuddy has produced, but that is explained on that page. That is the response your application would get!

If you are not sure what Loginbuddy can do for you, please refer to **Deployment**, **Development** and ***Configuration** in this WIKI.

## Add a new OpenID Provider

To do this you first need to clone this project! You also need to sign up at an OpenID Provider such as google. 

This is the short version of the **Configuration** document. Here you go:

### Within your OpenID Provider

- Create a developer account at your target OpenID Provider (try google for a start)
- Register an OAuth application using these details:
  - **redirect_uri:** *https://local.loginbuddy.net/callback*
- Note these values that google generates:
   - **client_id**
   - **client_secret**

### Within the Loginbuddy project

You need to update a few files:

- **{loginbuddy-project}/docker-build/add-ons/demosetup/config.json**
  - go to **loginbuddy.clients\[0].providers** which is a JSONArray. Next to **"server_loginbuddy"** add **, "google"**
  - go to **loginbuddy.providers.provider.google**. Configure the **client_id** and **client_secret** that was given to you by your provider
- **{loginbuddy-project}/docker-build/add-ons/demosetup/permissions.policy**
  - Uncomment these lines:
    -     permission java.net.SocketPermission "accounts.google.com", "connect,resolve";
          permission java.net.SocketPermission "oauth2.googleapis.com", "connect,resolve";
          permission java.net.SocketPermission "openidconnect.googleapis.com", "connect,resolve";
          permission java.net.SocketPermission "www.googleapis.com", "connect,resolve";
- your **hosts** file. On a MacBook this would be at **/etc/hosts**
  - add the below line (if you have not already done it):
  - **127.0.0.1 local.loginbuddy.net democlient.loginbuddy.net demoserver.loginbuddy.net**
- run the following commands at the root of Loginbuddy!
  - ```mvn clean install```  // this compiles the project
  - ```make build_all```  // this builds the Loginbuddy containers
  - ```make docker_run_demo```  // this will launch the demo environment
- Open a browser at **https://democlient.loginbuddy.net**
- Click **Democlient**
- Click **Submit**
- Select **google** (it has no logo but a default placeholder icon is shown)
- follow the prompts

In the final screen, copy the received content of the small text field and paste it into a JSON capable editor (i.e. https://jsonlint.com). You will 
see what data was received and created by Loginbuddy. That document would be send to your application!

For more info, look into the [Configuration](Configuration.md) document.