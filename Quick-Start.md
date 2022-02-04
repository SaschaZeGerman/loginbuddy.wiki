# Quick Start

To get going fast, make sure Docker and Docker-Compose are supported on your development machine. These instructions have been used on a MacBook, so, 
adjustments for Windows machines may be required.

## Launch the demo setup

The demosetup includes a democlient and a demoserver. Here are the steps: 

### Prepare ...

Add this line to your hosts file: **127.0.0.1 local.loginbuddy.net demoserver.loginbuddy.net democlient.loginbuddy.net**
- for MacBooks this would be done at: `/etc/hosts`
- for Windows this would be done at: `C:\Windows\System32\drivers\etc\hosts`

### If you have cloned the repository

If you want to re-launch Loginbuddy often, create a re-usable keypair for development purposes:

- `make initialize_dev`

**Using https:** Open a terminal and run this command from the root of the repository (./loginbuddy):

- `docker-compose -f docker-compose-demosetup.yml up`
- open a browser at `https://democlient.loginbuddy.net`
  - you will have to confirm SSL warnings. Loginbuddy produces self-signed certificates on the fly since it only supports HTTPS
  - if you ran the `make` command from above these warning will only appear the first time

**Using http:** If your browser does not support self-signed websites, use this:

- `docker-compose -f docker-compose-demosetup-http.yml up`
- open a browser at `http://democlient.loginbuddy.net`
- this allows you to run the demosetup using http only, but the demoed features are fewer

**Note:** When using **http**, the **SPA** democlient only simulates the usage of PKCE with fixed values since browsers do not support the creation of a sha256 value with **http**!

### If you have not cloned the repository

- copy the below content into a file that you name **docker-compose.yml**:
  - be sure to preserve the format, yaml is very picky!

        version: '3.4'
        services:
          loginbuddy-demosetup:
            image: saschazegerman/loginbuddy-demo:latest
            restart: always
            ports:
              - "80:80"
              - "443:443"
            environment:
              - "SUPPORT_OIDCDR=true"
          loginbuddy-oidcdr:
            image: saschazegerman/loginbuddy-oidcdr:latest
            restart: always

- in a terminal, cd into the directory where you have created the docker-compose.yml file and run this command:
  - `docker-compose up`
  - this will use ports 80 and 443
- open a browser:
  - `https://democlient.loginbuddy.net`
  - you will have to confirm SSL warnings. Loginbuddy produces self-signed certificates on the fly since it only supports HTTPS
- once you are done:
  - `ctrl + c`
  - `docker-compose own`

**Note:** this option does not support the demosetup with **http**!

## The demo flow

On the first screen you choose to use a webapplication or a single page app (SPA). Those are the two provided demo clients.
 
When following the screens, at some point you can choose the **FAKE** provider. If you have an OpenID provider that supports OpenID Connect Dynamic Registration available, you can choose that instead! (**Note:** The dynamic registration option is not available for the http demosetup).

When everything went well, you will get to a page that contains a window that displays the data that Loginbuddy has received from the OpenID Provider. It also contains data that Loginbuddy has produced.

That is the response your application would get!

If you are not sure what Loginbuddy can do for you, please refer to **Deployment**, **Development** and ***Configuration** in this WIKI.

## Add a new OpenID Provider

To do this you first need to clone this project! You also need to sign up at an OpenID Provider such as google. 

This is the short version of the **Configuration** document. Here you go:

### Within your OpenID Provider

- Create a developer account at your target OpenID Provider (try google for a start)
- Register an OAuth application using these details:
  - **client type:** *confidential* or *web application*
  - **redirect_uri:** *https://local.loginbuddy.net/callback*
- Note these values that google generates:
   - **client_id**
   - **client_secret**

### Within the Loginbuddy project

You need to update a few files:

- **{loginbuddy-project}/docker-build/add-ons/demosetup/config.json**
  - go to **loginbuddy.clients\[0].providers** which is a JSONArray. Next to **"server_loginbuddy"** add **, "google"**
  - go to **loginbuddy.providers\[2].provider.google**. Configure the **client_id** and **client_secret** that you noted earlier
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
- Click **Demo Client** // two are available, choose one
- Click **Submit**
- Select **google** (it has no logo but a default placeholder icon is shown)
- follow the prompts

In the final screen, copy the received content of the text field (if you have chosen *Demo client - Web Application*) and paste it into a JSON capable editor (i.e. https://jsonlint.com). You will 
see what data was received and created by Loginbuddy. That document would be received by your application!

When using Loginbuddy, your client application will always get the same response structure, no matter which provider was chosen by your users. This simplifies the development of your client. 

For more info, look into the [Configuration](Configuration) document.