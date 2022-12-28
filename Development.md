# Development

In this document you should find all details that are needed to get started with modifying or extending Loginbuddy. It may also be interesting if you 
want to learn more about Loginbuddys internals.

There is no development required for using Loginbuddy. Clients and providers can be specified in configuration files!

## How it's implemented

Loginbuddy is a java web application running in apache tomcat. The Docker image is based on tomcat:jdk11-openjdk. The Dockerfile shows all details.

It uses no database, only an internal cache. It runs with a security manager. All default tomcat applications are removed, only Loginbuddy is installed.

**NOTE: This is a *Spring* free implementation! If you are looking for a Spring project, please search somewhere else! Loginbuddy 
is handcrafted, for the good and the bad!**

## Getting started with Loginbuddy development

To build Loginbuddy you need these tools:

- java jdk11
- maven
- docker
- docker-compose
- make // this is for your convenience. If not available its commands can be run manually

**TIP:** start by adding a provider using the samples project. It allows you to get familiar with Loginbuddy without the need to code anything immediately! 

### Building and using the development container of Loginbuddy

I have only used Loginbuddy on a MacBook, if you run it on Windows, some instructions may need to be adjusted!

* Preparation
  * Clone the Loginbuddy repo:  `git clone https://github.com/SaschaZeGerman/loginbuddy.git` 
  * Modify your hosts file, add **127.0.0.1 loginbuddy-sidecar loginbuddy-oidcdr local.loginbuddy.net democlient.loginbuddy.net demoserver.loginbuddy.net soapui.loginbuddy.net**
  * For MacBooks this would be done at `sudo vi /etc/hosts`
* Run `sh initialize-dev-environment.sh`
  * This will create a .env file and a private key for development purposes
* Run `make build_all`
  * This will compile all sources and build new versions of Loginbuddy docker images
* Run `docker-compose -f docker-compose-dev.yml up`
  * This will launch Loginbuddy
  * This will use ports 80 (http), 443 (https), 8000 (remote debugging), 9010 and 9011 (JMX)
* What to do now
  * connect to Loginbuddy using a client: `curl -ik https://local.loginbuddy.net/.well-known/openid-configuration`  // returns the discovery document
  * any client request will fail since Loginbuddy has not been configured yet
* To stop Loginbuddy, press *Ctrl+C* in the terminal where you launched Loginbuddy. Then run `docker-compose -f docker-compose-dev.yml down`

**Tip**: when building Loginbuddy often, run this command from time to time to remove dangling images:

`docker rmi $(docker images -f "dangling=true" -q)`

### Loginbuddy configuration

Loginbuddy requires four different configuration files. The files are loaded via tomcat context, specified in *server.xml*.

The permissions file is copied to tomcat during container build time.

The json files are reflected in java classes using [jackson](https://github.com/FasterXML/jackson).

To load the *discovery.json* and *config.json* files a custom object factory is used.

All configuration classes are found in this package:

- net.loginbuddy.server.config

As a reminder, these are the files:

- **./net.loginbuddy.service/src/main/resources/config.json**:
  - configure your clients as OAuth clients to Loginbuddy
  - configure supported OpenID Connect providers
- **./net.loginbuddy.service/src/main/resources/discovery.json**
  - configure Loginbuddys endpoints as specified in [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
  - Loginbuddy uses this by itself and publishes it via its own **/.well-known/openid-configuration** API
  - Generally only an update value for {your-domain} is needed
- **./net.loginbuddy.service/src/main/resources/permissions.policy**
  - this file handles permissions (mainly *SocketPermissions*)
  - Loginbuddy only connects to domains that are specified in this file
- **./net.loginbuddy.service/src/main/resources/loginbuddy.properties**
  - properties that mainly control lifetimes of sessions and tokens
  - custom configuration loader are also specified here

To find examples, have a look at the demo setup and the docker environment for API tests:

- {loginbuddy-test}/docker-build/add-ons/demosetup
- {loginbuddy-test}/apitest/docker

In general, when using Loginbuddy, you will only care about *config.json* to add a provider and *permissions.policy* to add socket permissions.

For more details on the configuration look at document: [Configuration](Configuration).
 
### Debugging

If you are using IntelliJ, create a Remote Debug configuration like this:

- Look for: `Run Configurations`
- Add: `Remote`
- give it a name, e.g. `docker loginbuddy`
- Host: `localhost`
- Port: `8000`

After you have launched the container, click the **Debug** button in IntelliJ's UI. You will now be connected and are able to 
debug any code found in **net.loginbuddy.service/src/main/**. Repeat this process for other modules. When using other IDEs follow their guide for remote debugging.

**TIP:**

Debugging comes in handy after configuring a new provider which may fail. There are typical reasons for that:

- **missing socket permissions**: Loginbuddy connects to the provider the first time in the class `net/loginbuddy/service/client/CallbackHandlerCode.java`
  - in that class, search `MsgResponse tokenResponse` (currently near line 64)
  - set a break point at that line and follow the flow
- **unsupported parameters**: Although providers should ignore unsupported parameters, some fail. For example, when using **PKCE** with LinkedIn an error is returned
  - start your investigation in `net/loginbuddy/service/client/Callback.java`
  - errors will be returned to that class, it implements the redirect_uri

### JMX

JConsole can be used to connect to Loginbuddy and inspect the JVM:

```jconsole local.loginbuddy.net:9010```

After JConsole launched it may take a moment until data is shown.

### Testing

Loginbuddy certainly implements JUnit tests. But Loginbuddy also leverages API tests. These are implemented using SOAPUI. To run API tests refer to this project:

- [loginbuddy-test](https://github.com/SaschaZeGerman/loginbuddy-test)**.

## Ideas for implementations

Generally, Loginbuddy does not require implementation updates for just using it. However, here is a list of tasks that may be useful:

### Custom Configuration Loader

Loginbuddy provides a management API to retrieve and update configurations. However, by default updates are not supported. A custom configuration loader is 
required to activate that feature. Here are the steps:

1. Either extend `net.loginbuddy.service.config.loginbuddy.Defaultloader` or implement `net.loginbuddy.service.config.loginbuddy.LoginbuddyLoader`
2. Update `{loginbuddy}/src/main/resources/loginbuddy.properties` and specify your classname as `config.loginbuddy.loader.default`
3. Build Loginbuddy. If your class is part of the Loginbuddy module *net.loginbuddy.server* your class will be available of out the box. Otherwise add your class to the classpath
4. When lauching Loginbuddy find this message in the logs: `Custom LoginbuddyLoader was successfully initiated! Class: '{your-classname}`. If loading the class failed an error gets logged.

Your class will now be used to retrieve and update data!

To test your classes you may run the api test suite. This is done using SOAPUI as documented in the instructions further up for *Testing*.

**TIP:** The project *loginbuddy-test* implements a custom loader for testing purposes. Have a look there to see how it works!

## Validating messages exchanged via *loginbuddy-oidcdr*

Since that container is not running in security mode, it may connect to any unknown OpenID provider. Therefore, any received messages could potentially be harmful.

In order to address that, you may implement validations for responses. There are no-op implementations here that may be extended:

- `net.loginbuddy.oidcdr/src/main/java/net/loginbuddy/oidcdr/oidc/validation`

You will find an interface and also implementations of verifiers that are used in classes in the above package.