# Loginbuddy in public

**NOTE:** This needs to be reviewed!

To use loginbuddy as part of a real system, it needs to have a valid SSL certificate. Achieving this is quite simple. 
[Let's Encrypt](https://letsencrypt.org) is a Certificate Authority (CA) that issues certificates for free! The signed certificates are valid for 3 months and can 
be renewed as often as needed.

However, you need to satisfy these requirements:

- you need to own a domain name that you are in control of
  - meaning, you need to register the desired hostname
- you need a platform that supports docker and is accessible on the internet

## Digitalocean

This is not an advertisement for [digitalocean.com](https://www.digitalocean.com), but I have tried the described approach below 
on that platform and it worked very well. You can do the following:

- register yourself at digitalocean and create a so-called *droplet*
- in the options to choose from, select *one-click apps*
  - here you will find the option *Docker \<version\>*. This is a docker enabled Ubuntu droplet
  - choose the cheapest one, USD $5,--/ month
- once that is launched, follow digitalocean's instructions on creating valid users and enabling ssh
- when this is done, the menu *Networking* on the left side of the screen allows you to manage domain names and associate them with your droplet
  - to make this work, you have to update the DNS registration at your domains registrar
  - at the registrar configure it so that digitalocean manages the DNS names

Now, if you got this working, which took you probably a few hours for the first time (not because it is complicated, but because it is ... well ... the first time)
 you can login to your droplet via ssh and install *certbot-auto*. That is the client that will provide the signed certificate. The good news is 
 that digialocean has a very good API that let's you automate practically all required steps later on if you like!
 
The main idea is to install a signed cert in your droplet and map loginbuddy to it via a volume in docker-compose. Here are the steps:

On the droplet console:

**Create directories:**

```
$ mkdir /opt/certs
$ mkdir /opt/certbot
$ mkdir /opt/loginbuddy
```
## Let's Encrypt

**Install certbot-auto:** 
 
```
$ curl -o /opt/certbot/certbot-auto https://dl.eff.org/certbot-auto
$ chmod a+x /opt/certbot/certbot-auto
```

**Create your private key and a CSR:**

```
$ cd /opt/certs
$ openssl req -out server.csr -new -newkey rsa:2048 -nodes -keyout server.key -subj "/CN=your-hostname" // You can certainly include C... ST... L... O... in your subject
```

**Verify that port 80 is open:**

Certbot will start a standalone web server for verification purposes and will place a file on your system. It will then 
try to retrieve that file via an http request.
  
```
$ ufw status  // port 80 is most likey not listed
$ ufw allow 80/tcp // opens port 80
```

**Run certbot-auto:**

The command below *simulates* the process. Use this option '--staging' while you are testing with certbot. Otherwise 
you will run into rate limit issues and BOOOOOMMM you are banned for some time!

The command below executes certbot in a non-interactive mode. The signed certificate will be placed at */opt/certs/signed.pem*. 

```
$ cd /opt/certbot
$ ./certbot-auto certonly --csr /opt/certs/server.csr --standalone --staging --email your@email.com --non-interactive --agree-tos --cert-path /opt/certs/signed.pem
``` 

The first time cerbot-auto runs it will download some libraries. Nevertheless, at the end you should see a message like this:

*Congratulations! Your certificate and chain have been saved ...*

If you run ```ls -l``` you should find files called **0000_chain.pem 0001_chain.pem**. The first file is the CA, in this 
case *CN = Fake LE Root X1*, the second one is your signed cert in combination with the CA cert!

In addition, **/opt/certs/signed.pem** was created which is your signed cert.

**Run certbot-auto - the real thing:**

Remove the test-certificates and get your real signed certificate!

```
$ cd /opt/certs
$ rm signed.pem

$ cd /opt/certbot
$ remove 000*

# the switch --staging has been removed!
$ ./certbot-auto certonly --csr /opt/certs/server.csr --standalone --email your@email.com --non-interactive --agree-tos --cert-path /opt/certs/signed.pem
```

*Congratulations! Your certificate and chain have been saved ...*

This time Let's Encrypt has signed your certificate using the 'real' CA! Check it by running this command, look for *Issuer* within the print out:

```
$ openssl x509 -in /opt/certs/signed.pem -text -noout
```

Now, lets update the private key and create a p12 file which will be used by tomcat (You have to provide a password! For 
testing, just use 'changeit'. In all other cases use a unique password!).

To make this work we can either use **0001_chain.pem** or combine **signed.pem** and **0001_chain.pem**:

```
$ cd /opt/certs
$ cat signed.pem /opt/certbot/0000_chain.pem > loginbuddy_signed.pem // creating the certificate chain
$ openssl pkcs12 -export -in loginbuddy_signed.pem -inkey server.key -name "loginbuddy" -out loginbuddy.p12
$ openssl pkcs12 -info -in loginbuddy.p12 // view the content of the p12 file
``` 

Very good! You have now got everything you need to get your first loginbuddy container running, including a 'real' SSL certificate!

## Launching Loginbuddy

To make your life easy, copy a few example files onto your droplet.

Copy the local file **docker-build/add-ons/server/catalina.policy** to your droplet into the directory **/opt/loginbuddy/catalina.policy**. 
Modify the copy to end with this line:

```
  permission ...
  permission java.net.SocketPermission "your-hostname", "connect,resolve";
};
```

Copy the local file **web/config/config.json** to your droplet into the directory **/opt/loginbuddy/config.json**. Update 
all occurences of *local.logindbuddy.net* and *server.loginbuddy.net* with your hostname!

Copy the provided example file **docker-compose.yml** and place it on your droplet at **/opt/loginbuddy/docker-compose.yml**.

Uncomment all lines as of *version: '3.4'* and update the hostname!

Now open port 443:

```
$ ufw allow 443/tcp
$ ufw status // it should appear in the list of open ports
```

Finally, it is time to give it a try!

```
$ cd /opt/loginbuddy
$ docker-compose up -d
```

**NOTE:** It may take a few minutes for Loginbuddy to start up! Be patient, we have chosen the cheapest droplet!

Open a browser and open Loginbuddy at **https://your-hostname**.