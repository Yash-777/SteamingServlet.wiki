#### WSDL2Java: Building stubs, skeletons, and data types from WSDl

 * [`Axis`1.x](http://axis.apache.org/axis/) [architecture](http://axis.apache.org/axis/java/architecture-guide.html), [`Class Strucutre`](http://axis.apache.org/axis/java/user-guide.html#Step_3:_Create_Bindings_using_WSDL2Java)
 * [Axis2 Standard Binary Distribution](https://axis.apache.org/axis2/java/core/download.cgi)

Online WSDL:
 * [**`SOAP Interop Interface`**](http://www.soapclient.com/SoapTest.html)
 * [dneonline.com/calculator.asmx](http://www.dneonline.com/calculator.asmx)
 * [w3schools/tempconvert.asmx](https://www.w3schools.com/xml/tempconvert.asmx?wsdl)

| [Soap UI test for calculator wsdl](https://www.soapui.org/soap-and-wsdl/getting-started.html?gclid=CMOpgKnAjpgCFRBbagodxyzOqg) |
| :-- |
| ![](https://www.soapui.org/soapui/media/images/stories/soapwsdl/wsdl-request-gettingsstarted-2_new.png) |

> Online Soap client GUI:

This is a simple webservice testing tool that allows you to debug WSDL files - view the list of functions, see what XML needs to be sent to each one, customize it, get the response, etc.
 * [plumvoice.com/Soap Tester](https://www.plumvoice.com/soaptester/)
 * [tomi.vanek.sk](https://tomi.vanek.sk/)
 * [wsdlbrowser](https://wsdlbrowser.com/)
 * [Generic SOAP Client - SoapTest](http://www.soapclient.com/SoapTest.html)


---

> [JAXB hello world example](https://mkyong.com/java/jaxb-hello-world-example/)

```java
package com.mkyong.yash.ws;
 
import javax.jws.WebMethod;
import javax.jws.WebService;
import javax.jws.soap.SOAPBinding;
import javax.jws.soap.SOAPBinding.Style;
 
//Service Endpoint Interface
@WebService
@SOAPBinding(style = Style.RPC)
public interface HelloWorld{
    @WebMethod String getHelloWorldAsString(String name);
    @WebMethod String getSampleText();
}

@WebService(endpointInterface = "com.mkyong.yash.ws.HelloWorld")
public class HelloWorldImpl implements HelloWorld{
 
    @Override
    public String getHelloWorldAsString(String name) {
        return "Hello World JAX-WS " + name;
    }

    @Override
    public String getSampleText() {
        return "Hello World JAX-WS  YYYY";
    }
}
```

```java
//Endpoint publisher
public class HelloWorldPublisher{
    public static void main(String[] args) {
        Endpoint.publish("http://localhost:9999/ws/hello", new HelloWorldImpl());
    }
}
```

Call from Clients:

```java
// http://www.soapclient.com/interop/rpcEnc.wsdl
// wsimport -XdisableSSLHostnameVerification -keep http://localhost:9999/ws/hello?wsdl
HelloWorldImplService helloService = new HelloWorldImplService();
HelloWorld hello = helloService.getHelloWorldImplPort();

System.out.println(hello.getHelloWorldAsString("mkyong"));
System.out.println(hello.getSampleText());

// java -cp C:/Yash/axis-1_4/lib/* org.apache.axis.wsdl.WSDL2Java http://localhost:9999/ws/hello?wsdl
java.net.URL endpointURL = new java.net.URL("http://localhost:9999/ws/hello");
javax.xml.rpc.Service service = new org.apache.axis.client.Service();
((org.apache.axis.client.Service) service).setTypeMappingVersion("1.1");
HelloWorldImplPortBindingStub obj_axis = new HelloWorldImplPortBindingStub(endpointURL, service);
String text = obj_axis.getSampleText();
System.out.println("Response: "+ text);

// WSDL2Java -uri http://localhost:9999/ws/hello?wsdl
HelloWorldImplServiceStub obj_axis2 = new HelloWorldImplServiceStub();
GetSampleTextResponse sampleText = obj_axis2.getSampleText(new GetSampleText());
System.out.println("Response: "+ sampleText.get_return());
```
---

#### Axis <sup>[User-gide](http://axis.apache.org/axis/java/user-guide.html#)</sup>

```
$ set CLASSPATH=C:\Yash\WebServices\axis-1_4\lib
$ 1. java org.apache.axis.wsdl.WSDL2Java http://localhost:9999/ws/hello?wsdl
$ 2. java org.apache.axis.wsdl.WSDL2Java D:/Yash/HellowWorld.xml
```

> Second `loacalPath.wsdl` is used when we get `java.net.ConnectException` for the WSDL URL.

```
$ java -cp C:/Yash/WebServices/axis-1_4/lib/* org.apache.axis.wsdl.WSDL2Java http://localhost:9999/ws/hello?wsdl
$ java -cp C:/Yash/WebServices/axis-1_4/lib/* org.apache.axis.wsdl.WSDL2Java http://www.dneonline.com/calculator.asmx
	java.net.ConnectException: Connection timed out: connect

$ java -cp C:/Yash/WebServices/axis-1_4/lib/* org.apache.axis.wsdl.WSDL2Java Calulator.xml
```

- Unable to find required classes (javax.activation.DataHandler and javax.mail.internet.MimeMultipart). Attachment support is disabled.
Adding javax.mail-api-1.6.0.jar to class-path is sufficent to [solve the issue](https://stackoverflow.com/a/20450349/5081877)


Direct download page [axis](https://axis.apache.org/axis/java/core/download.cgi) [`1.4zip`](http://apache.mirrors.hoobly.com/axis/axis/java/1.4/)

---

#### Axis2 <sup>[User-gide](https://axis.apache.org/axis2/java/core/docs/installationguide.html)</sup>

```
$ AXIS2_HOME = C:\Yash\WebServices\axis2-1.7.9, Path = %AXIS2_HOME%\bin
$ WSDL2Java -uri http://localhost:9999/ws/hello?wsdl
$ WSDL2Java -uri D:/Yash/HellowWorld.xml

set path=%path%;C:\Yash\WebServices\axis2-1.7.9\bin; -- No spaces in between path=path.
```

Download and unpack the Axis2 Standard Binary Distribution into a convenient location so that the distribution resides in its own directory. Set an environment variable AXIS2_HOME to the pathname of the extracted directory of Axis2 (Eg: /opt/axis2-1.7.9). Direct download page  [`axis2`](http://www.apache.org/dyn/closer.lua/axis/axis2/java/core/1.7.9/axis2-1.7.9-bin.zip)

---

Pom dependencies:

```
// Axis 1.4
dependency: javax.xml.soap:saaj-api:1.3.4
dependency: javax.xml:jaxrpc-api:1.1
dependency: org.apache.axis:axis:1.4
dependency: wsdl4j:wsdl4j:1.6.2
dependency: xalan:xalan:2.7.1
dependency: xerces:xercesImpl:2.11.0
dependency: net.sf.saxon:Saxon-HE:9.7.0-15
// NoClassDefFoundError: org/apache/commons/discovery/tools/DiscoverSingleton
dependency: commons-discovery:commons-discovery:0.5

// AXIS 2
dependency: org.apache.axis2:axis2:1.6.2
// ClassNotFoundException: org.apache.axis2.transport.local.LocalTransportSender
dependency: org.apache.ws.commons.axiom:axiom-api:1.2.22
// java.lang.ClassNotFoundException: org.apache.axis2.transport.http.CommonsHTTPTransportSender
dependency: org.apache.axis2:axis2-transport-local:1.7.9
// java.lang.ClassNotFoundException: javax.mail.internet.ParseException
dependency: javax.mail:javax.mail-api:1.6.0
```