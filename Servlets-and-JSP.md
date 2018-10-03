#### [Common Gateway Interface](http://www.oreilly.com/openbook/cgi/ch01_01.html) <sup>[wiki](https://en.wikipedia.org/wiki/Common_Gateway_Interface)</sup>

In computing, Common Gateway Interface offers a standard protocol for web servers to execute programs that execute like Console applications running on a server that generates web pages dynamically.

 ![](http://www.oreilly.com/openbook/cgi/figs/cgi0101.gif)

-----

### Java Servlet Technology [Overview](http://www.oracle.com/technetwork/java/javaee/servlet/index.html)

Servlets are the Java platform technology of choice for extending and enhancing Web servers. Servlets provide a component-based, platform-independent method for building Web-based applications, without the performance limitations of CGI programs. 
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Servlets have access to the entire family of Java APIs, including the JDBC API to access enterprise databases. Servlets can also access a library of HTTP-specific calls and receive all the benefits of the mature Java language, including portability, performance, reusability, and crash protection. 

----

#### [Servlet API specification](https://javaee.github.io/servlet-spec/)

Java Servlet is the foundation web specification in the Java Enterprise Platform. Developers can build web applications using the Servlet API to interact with the request/response workflow. This project provides information on the continued development of the Java Servlet specification.

_Java Servlets is a JCP Standard technology for interacting with the web on the Java EE platform._

 * [What Is a Servlet?](https://docs.oracle.com/javaee/5/tutorial/doc/bnafe.html)
A servlet is a Java programming language class that is used to extend the capabilities of servers that host applications accessed by means of a request-response programming model. Although servlets can respond to any type of request, they are commonly used to extend the applications hosted by web servers. For such applications, Java Servlet technology defines HTTP-specific servlet classes.

-----

The Servlet 3.0 deployment descriptor must be named "_**WEB-INF/web.xml**_" in the web application's war file.
All Servlet deployment descriptors must indicate the web application schema by using the Java EE
<br />
Java EE: [XML Schemas for Java EE Deployment Descriptors](http://www.oracle.com/webfolder/technetwork/jsc/xml/ns/javaee/index.html)
	
```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app 
	xmlns="http://java.sun.com/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
                            http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
	version="3.0">

  <servlet>
    <servlet-name>Jersey Web Services</servlet-name>
    <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
    <init-param>
    <!-- JBOSS « The URI scheme vfs of the URI vfs:/C:/jboss/bin/content/
    Try using a different deployment mechanism such as explicitly declaring root resource 
    and provider classes using an extension of javax.ws.rs.core.Application
    <param-name>javax.ws.rs.core.Application</param-name>
     -->
      <param-name>com.sun.jersey.config.property.packages</param-name>
      <param-value>com.github.jersey.files</param-value>
    </init-param>
    <init-param>
      <param-name>com.sun.jersey.api.json.POJOMappingFeature</param-name>
      <param-value>true</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>Jersey Web Services</servlet-name>
    <url-pattern>/jersey/*</url-pattern>
  </servlet-mapping>
  
</web-app>
```

* [Tomcat container managed security](https://github.com/Yash-777/SteamingServlet/wiki/Tomcat-container-managed-security)

-----

#### [Model-View-Controller (MVC) architecture](http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro3.html#wp75556).

This version of the Duke's Bookstore application is organized along the Model-View-Controller (MVC) architecture. The MVC architecture is a widely used architectural approach for interactive applications that distributes functionality among application objects so as to minimize the degree of coupling between the objects. To achieve this, it divides applications into three layers: model, view, and controller. Each layer handles specific tasks and has responsibilities to the other layers:

 * The model represents business data, along with business logic or operations that govern access and modification of this business data. The model notifies views when it changes and lets the view query the model about its state. It also lets the controller access application functionality encapsulated by the model. In the Duke's Bookstore application, the shopping cart and database access object contain the business logic for the application.
 * The view renders the contents of a model. It gets data from the model and specifies how that data should be presented. It updates data presentation when the model changes. A view also forwards user input to a controller. The Duke's Bookstore JSP pages format the data stored in the session-scoped shopping cart and the page-scoped database bean.
 * The controller defines application behavior. It dispatches user requests and selects views for presentation. It interprets user inputs and maps them into actions to be performed by the model. In a web application, user inputs are HTTP GET and POST requests. A controller selects the next view to display based on the user interactions and the outcome of the model operations. In the Duke's Bookstore application, the Dispatcher servlet is the controller. It examines the request URL, creates and initializes a session-scoped JavaBeans component--the shopping cart--and dispatches requests to view JSP pages.

-----

#### JavaServer Pages Technology J2EE 1.4 [`APIs`](https://docs.oracle.com/javaee/1.4/tutorial/doc/Overview7.html) [`Tutorial`](https://docs.oracle.com/javaee/1.4/tutorial/doc/index.html), [2.0 specification](http://jcp.org/en/jsr/detail?id=152)

_lets you put snippets of servlet code directly into a text-based document. A JSP page is a text-based document that contains two types of text: static data (which can be expressed in any text-based format such as HTML, WML, and XML) and JSP elements, which determine how the page constructs dynamic content._

##### [Implicit Objects](http://docs.oracle.com/javaee/5/tutorial/doc/bnahq.html#bnaij)

JSP Implicit objects are created by the web container. These implicit objects are Java objects that implement interfaces in the Servlet and JSP API. Scripting elements in a JSP page can make use of these JSP implicit objects.

The JSP expression language defines a set of implicit objects:

| JSP Implicit Objects | instance of |
| :-- | :-- |
| out | javax.servlet.jsp.JspWriter |
| request | javax.servlet.http.HttpServletRequest |
| response | javax.servlet.http.HttpServletResponse |
| config | javax.servlet.ServletConfig |
| application | javax.servlet.ServletContext |
| session | javax.servlet.http.HttpSession |
| page | java.lang.Object |
| pageContext | javax.servlet.jsp.PageContext |
| exception | java.lang.Throwable |


JSP [Directives]() are used to control how the web container translates and executes the JSP page.

The JavaServer Pages Standard Tag Library (JSTL) encapsulates core functionality common to many JSP applications. Instead of mixing tags from numerous vendors in your JSP applications, you employ a single, standard set of tags. This standardization allows you to deploy your applications on any JSP container that supports JSTL and makes it more likely that the implementation of the tags is optimized.

JSTL has iterator and conditional tags for handling flow control, tags for manipulating XML documents, internationalization tags, tags for accessing databases using SQL, and commonly used functions.        

> List of products from servlet to jsp: <sup>[Example](https://stackoverflow.com/a/8646390/5081877)</sup>

```
List<Product> products = new ArrayList<>();
request.setAttribute("products", products);
```
Tag library directives (`<%@taglib ... %>`) import custom tag libraries. Expression Language [`${var}`](https://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro7.html) to get data from the variable.
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<table>
  <c:forEach items="${products}" var="product">
    <tr>
      <td><c:out value="${product.tareWeight}" /></td>
      <td><c:out value="${product.barCode}" /></td>
    </tr>
  </c:forEach>
</table>
```

---

#### [Application Servers](https://docs.oracle.com/cd/E40938_01/doc.74/e40142/work_app_servers.htm#NBDAG2194)

A server is a computer that serves up applications. Any computer can be turned into a server if you install server software and connect the computer to the Internet.

A Java EE application server, also known as a Java EE container, is any server that is fully compliant with the J2EE or Java EE platforms. Unlike a regular web server, an application server can run full enterprise applications, EJB modules, and web services. It can also manage transactions of persistent entity objects and communicate with databases.

 * [Java Server-Side Programming](https://www.ntu.edu.sg/home/ehchua/programming/java/JavaServlets.html)

-----

#### [Web Application Specifications](https://wiki.apache.org/tomcat/Specifications#Java_Servlet_Specifications)

This section provides a list of API specifications which are implemented by Apache Tomcat.

The specifications are developed and maintained by the Java Community Process (JCP). The members of the JCP are coming from software industry, other organizations like the Apache Software Foundation (ASF), educational institutions but include also individual (personal) members.
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Each specifications starts its life as a so-called Java Specification Request JSR. The JSRs are also known by the unique number they receive once the specification process starts. On the web site of the JCP you can find an overview page for each spec, and a separate download page. The download page lists various stages of each spec reflecting the development process of JCP specs. Examples are "Early Draft Review", "Public Final Draft" and "Final Release". You would like to make sure that you always access the latest documents.

Different Tomcat versions implement different versions of the specifications (see [main site](http://tomcat.apache.org/whichversion.html), [wiki](https://wiki.apache.org/tomcat/TomcatVersions)).

| Servlet Spec | JSP Spec | EL Spec | WebSocket Spec | JASPIC Spec | Apache Tomcat Version | Supported Java Versions
| :--: | :--: | :--: | :--:  | :--:  | :--: | :--: |
| 4.0 |	2.3	| 3.0 |	1.1	| 1.1 | 9.0.x | 8 and later |
| 3.1 | 2.3	| 3.0 | 1.1 | 1.1 | 8.5.x | 7 and later |
| 3.1 | 2.3 | 3.0 | 1.1	| N/A | 8.0.x (superseded) | 7 and later |
| 3.0 | 2.2	| 2.2 | 1.1 | N/A | 7.0.x | 6 and later (7 and later for WebSocket) |