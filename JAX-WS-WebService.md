Welcome to JAX-WS Tutorial. Web Services work on client-server model where they communicate over the network. Server side component provides the endpoint URL where service is located and client application can invoke different methods.

There are two types of web services:

 * SOAP Web Services
 * Restful Web Services

#### SOAP (Simple Object Access Protocol)

> SOAP

SOAP stands for Simple Object Access Protocol. SOAP is an XML based industry standard protocol for designing and developing web services. Since it’s XML based, it’s platform and language independent. So our server can be based on JAVA and client can be on .NET, PHP etc. and vice versa.

> WSDL

WSDL stands for Web Service Description Language. WSDL is an XML based document that provides technical details about the web service. Some of the useful information in WSDL document are: `method name, port types, service end point, binding, method parameters` etc.

Some of the different tags in WSDL xml are:

xsd:import namespace and schemaLocation: provides WSDL URL and unique namespace for web service.
message: for method arguments
part: for method argument name and type
portType: service name, there can be multiple services in a wsdl document.
operation: contains method name
soap:address for endpoint URL.
> UDDI

UDDI is acronym for Universal Description, Discovery and Integration. UDDI is a directory of web services where client applications can lookup for web services. Web Services can register to the UDDI server and make them available to client applications.

There are two ways to create web service:

 * Contract last or Bottom up approach: In this approach we first create the implementation and then generate the WSDL file from it. Our implementation fits in this category.
 * Contract first or Top Down Approach: In this approach, we first create the web service contract i.e. WSDL file and then create the implementation for it.


SOAP web service style
 * document or literal (wrapped)
 * document or literal
 * Rpc or encoded

 * [SOAP Webservices in Java Example using Eclipse](https://www.journaldev.com/9131/soap-webservices-in-java-example-eclipse)
 * [Journaldev RPC](https://www.journaldev.com/9123/jax-ws-tutorial)
 
We can create SOAP web services in RPC style or Document style. We can use any of these styles to create web services, the different is seen in the way WSDL file is generated.
 
> You can change the WSDL document name but it’s good to have it with implementation class name to avoid confusion later on.
> You can also access web service WSDL file through browser by appending ?wsdl to the web service endpoint.

We can use **wsimport** utility to generate the client stubs. This utility comes with standard installation of JDK. Below image shows what all java classes we get when we run this utility.

 ![](https://cdn.journaldev.com/wp-content/uploads/2015/10/wsimport-utility-parse-wsdl-450x293.png)