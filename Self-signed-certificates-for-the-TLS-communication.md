#### Self-signed certificates

Self-signed certificates are useful for developing and testing an application. However, users are warned that the application is signed with an untrusted certificate and asked if they want to run the application. To provide users with more confidence to run your application, use a certificate issued by a recognized certificate authority.

Since we are developers, let’s generate a self-signed certificate to get started quickly with development of our application. By default java is shipped with a **keytool** which can generate self-signed-certificates and create a keystore.

The **SSL or TLS handshake**<sup>[IBM](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10660_.htm)</sup> enables the SSL or TLS client and server to establish the secret keys with which they communicate.

[**Creating self-signed certificates for the TLS communication**](https://github.com/Yash-777/SpringBootApp/wiki/Jar-Code-Sign-Certificate) <sup>[keytool](https://docs.oracle.com/javase/tutorial/security/toolsign/step3.html)</sup>

_Java Keytool is a **key and certificate management utility**_. It allows users to manage their own **public/private key pairs and certificates**. It also allows users to cache certificates. _Java Keytool stores the keys and certificates in what is called a keystore_. By default the Java keystore is implemented as a file. It protects private keys with a password. A Keytool keystore contains the private key and any certificates necessary to complete a chain of trust and establish the trustworthiness of the primary certificate.

The keytool command creates the keystore named examplestore (if it doesn't already exist) in the same directory in which the command is executed. The command generates a public/private key pair for the entity whose distinguished name has a common name of Susan Jones and the organizational unit of Purchasing.

```
keytool -genkey -alias signFiles -keystore examplestore
```

The command creates a self-signed certificate that includes the public key and the distinguished-name information. (The distinguished name you supply will be used as the "subject" field in the certificate.) This certificate will be **valid for 90 days**, the default validity period if you don't specify a -validity option. The certificate is associated with the private key in a keystore entry referred to by the alias signFiles. _For the genkey command, options with default values include alias (whose default is mykey), validity (90 days), and keystore (the file named .keystore in your home directory). Required values include dname, storepass, and keypass._

**Single line of Command to generate JKS**: Create a JKS file for Server with below command on your shell or command prompt. Please make sure to change the information like company, location etc as per your need

```
keytool -genkey -alias MyServer -keyalg RSA -validity 1825 -keystore "MyServer.jks" -storetype JKS
-dname "CN=myserver.com,OU=My Company Name,O=My Organization,L=My Location,ST=My State,C=My Country Short Code" 
-keypass password -storepass password
```

#### Introduction to SSL/TLS
_**Transport Layer Security (TLS) and its predecessor, Secure Sockets Layer (SSL), are technologies which allow web browsers and web servers to communicate over a secured connection.**_ This means that the data being sent is encrypted by one side, transmitted, then decrypted by the other side before processing. This is a two-way process, meaning that both the server AND the browser encrypt all traffic before sending out data.

Another important aspect of the SSL/TLS protocol is Authentication. This means that during your initial attempt to communicate with a web server over a secure connection, that server will present your web browser with a set of credentials, in the form of a "Certificate", as proof the site is who and what it claims to be. In certain cases, the server may also request a Certificate from your web browser, asking for proof that you are who you claim to be. This is known as "Client Authentication," although in practice this is used more for business-to-business (B2B) transactions than with individual users. Most SSL-enabled web servers do not request Client Authentication.

---

> [**Sign the JAR File**](https://docs.oracle.com/javase/tutorial/security/toolsign/step4.html) using [`jarsigner.exe tool`](https://github.com/Yash-777/LearnJava/blob/master/JarSigner.txt)

Now you are ready to sign the JAR file. Type the following in your command window to sign the JAR file Count.jar, using the private key in the keystore entry aliased by signFiles, and to name the resulting signed JAR file sCount.jar:

```
jarsigner -keystore examplestore -signedjar sCount.jar Count.jar signFiles
```
You will be prompted for the store password and the private key password.

**Note**: _The jarsigner tool extracts the certificate from the keystore entry whose alias is signFiles and attaches it to the generated signature of the signed JAR file._

---

> [Configure SSL with Server](https://github.com/Yash-777/SpringBootApp/wiki/Generate-Java-Keystore-and-Self-Signed-Certificate,-Configure-with-Server)


#### Edit the [Tomcat Configuration File](https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html)
Tomcat can use two different implementations of SSL:

 * the JSSE implementation provided as part of the Java runtime (since 1.4)
 * the APR implementation, which uses the [OpenSSL](https://www.openssl.org/) engine by default.

The final step is to configure the Connector in the `$CATALINA_BASE/conf/server.xml` file, where $CATALINA_BASE represents the base directory for the Tomcat instance. An example <Connector> element for an SSL connector is included in the default server.xml file installed with Tomcat. To configure an SSL connector that uses JSSE, you will need to remove the comments and edit it so it looks something like this:

```xml
<!-- Define a SSL Coyote HTTP/1.1 Connector on port 8443 -->
<Connector
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           port="8443" maxThreads="200"
           scheme="https" secure="true" SSLEnabled="true"
           keystoreFile="${user.home}/.keystore" keystorePass="changeit"
           clientAuth="false" sslProtocol="TLS"/>
```
> Tomat assumes a keystore alias of "tomcat" unless you specify the keyAlias attribute on the Connector. Just add `keyAlias=mydomain`, or rename your alias to "tomcat" with the keytool.<sup>[stack](https://stackoverflow.com/a/22876641/5081877)</sup>

The APR connector uses different attributes for many SSL settings, **particularly keys and certificates**. An example of an APR configuration is:

```xml
<!-- Define a SSL Coyote HTTP/1.1 Connector on port 8443 -->
<Connector
           protocol="org.apache.coyote.http11.Http11AprProtocol"
           port="8443" maxThreads="200"
           scheme="https" secure="true" SSLEnabled="true"
           SSLCertificateFile="/usr/local/ssl/server.crt"
           SSLCertificateKeyFile="/usr/local/ssl/server.pem"
           SSLVerifyClient="optional" SSLProtocol="TLSv1+TLSv1.1+TLSv1.2"/>
```
