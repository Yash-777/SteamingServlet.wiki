#### [URL](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL), HTTP Request Response <sup>[wiki](https://github.com/Yash-777/SteamingServlet/wiki/HTTP-Request-Response)</sup>

<table style="width:100%; table-layout:fixed;">
  <colgroup>
    <col style="width:50%">
    <col style="width:50%">
  </colgroup>
  <tr>
    <th>Uniform Resource Locators (URLs)</th>
    <th>The Hypertext Transfer Protocol (HTTP) is designed to enable <br/>communications between <b>clients and servers</b></code></th>
  </tr>

  <tr>
    <td>
<p>A URL (Uniform Resource Locator) is the address of a unique resource on the internet. It is one of the key mechanisms used by browsers to retrieve published resources, such as HTML pages, CSS documents, images, and so on.
</p>

<img alt="image" src="https://github.com/user-attachments/assets/060e0a4d-e9f0-432d-83f5-7fcb67a25328" />
<br/>
<img alt="image" src="https://user-images.githubusercontent.com/17373064/222678978-a0372fcb-7841-408f-aac5-ad7161dea161.png" />

The [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) extends the Window object with two new properties — `Window.sessionStorage` and `Window.localStorage`. — invoking one of these will create an instance of the Storage object, through which data items can be set, retrieved, and removed. A different Storage object is used for the [`sessionStorage and localStorage` for each origin (domain)](https://stackoverflow.com/a/49323105/5081877).

[Document.cookie](https://stackoverflow.com/a/59051024/5081877) The Document property cookie lets you read and write cookies associated with the document. It serves as a getter and setter for the actual values of the cookies.
      <pre lang="javascript">
localStorage.setItem('colorSetting', '#a4509b');

document.cookie = "yummy_cookie=choco";
    </pre>
    </td>
    <td><p>
The HTTP/1.0 specification defined the GET, HEAD and POST methods and the HTTP/1.1 specification added five new methods: OPTIONS, PUT, DELETE, TRACE and CONNECT.
<br/>
HTTP response status codes indicate whether a specific HTTP request has been successfully completed. Responses are grouped in five classes:</p>
      <pre lang="xml">

 * [Informational responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses) (100 – 199)
 * [Successful responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#successful_responses) (200 – 299)
 * [Redirection messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages) (300 – 399)
 * [Client error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#client_error_responses) (400 – 499)
 * [Server error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses) (500 – 599)
      </pre>

👉 Example
      <pre lang="java">
@RequestMapping(value = "/user/{id}", method = RequestMethod.GET)
public ResponseEntity<User> getUser(@PathVariable Long id) {
    return Optional
            .ofNullable( userRepository.findOne(id) )
            .map( user -> ResponseEntity.ok().body(user) )          //200 OK
            .orElseGet( () -> ResponseEntity.notFound().build() );  //404 Not found
}
      </pre>
    </td>
  </tr>
</table>

> **HTTP Request & Response (Object Marshalling, unmarshalling)?**
In HTTP communication, marshalling converts Java objects to JSON/XML for requests, and unmarshalling converts responses back to Java objects.

> **Is marshalling the same as serialization?** Serialization is Java-specific; marshalling is broader and used in HTTP, REST, and RPC.


#### Hypertext Transfer Protocol (HTTP) response status codes. <sup>[wiki](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)</sup>

Status codes are issued by a server in response to a client's request made to the server.

> Request methods

**HTTP functions** as a request–response protocol in the client–server computing model. A web browser, for example, may be the client and an application running on a computer hosting a website may be the server. The client submits an HTTP request message to the server. The server, which provides resources such as HTML files and other content, or performs other functions on behalf of the client, returns a response message to the client. The response contains completion status information about the request and may also contain requested content in its message body.

_The [`HTTP/1.0`](https://tools.ietf.org/html/rfc1945#section-8) specification defined the **`GET, HEAD and POST`** methods and the [`HTTP/1.1`](https://tools.ietf.org/html/rfc2616#section-9) specification added five new methods: **`OPTIONS, PUT, DELETE, TRACE and CONNECT`**._ 

 * https://yash-777.github.io/ -> 404 There isn't a GitHub Pages site here.
 * 401 Unauthorized : https://chatgpt.com/backend-api/conversation/6aeb6d51-f648-83ee-adf6-3ec824170404/interpreter/download?download_intent=true&message_id=08fd70d7-374e-4f61-b055-6c7e8458eaf1&sandbox_path=%2Fmnt%2Fdata%2FCodeTrove_WebSockets_Infographic.gif `{"detail":{"message":"Unauthorized - Access token is missing"}}`

---

```java
package com.github.yash777.myworld.api.exceptions.global;

@AllArgsConstructor @Getter
public enum APIStatusCodes {
	SUCCESS("200", "Success."),
	HTTP_METHOD_NOT_SUPPORTED("400", "Http Method Not Supported."),
	INTERNAL_SERVER_ERROR("500", "Internal Server Error."), 
	
	GENERIC_OR_UNKNOWN_ERROR("4001", "Generic Or Unknown Error."),
	REQUIRED_FIELDS_VALIDATION_ERRORS("1001", "Some Required Fields are Blank.");
	
	private String code, message;
}
```

---

<table ><tbody ><tr></tr><tr><td><details ><summary>🗂️ HTTP 3XX Status Code's

<ul>
 <li>HTTP 301 Status Code (Moved Permanently): https://infrastructure.aws/ Redirect (HTTP 301 Status)
   <p>301 Moved Permanently: The server is issuing a permanent redirect: the requested resource has moved to a new URL provided in the Location header. Clients (browsers, search engines) should update their references to this new URL accordingly.</p>
 <li>

</ul>

</summary><hr>
<h6></h6>

Quick Reference Table of Common HTTP Redirect Status Codes:

| Status | Code | Purpose                               | Notes                                                                    |
| ------ | ---- | ------------------------------------- | ------------------------------------------------------------------------ |
| 300    | 300  | Multiple Choices                      | Rarely used; user may select from options.([Wikipedia][1])               |
| 301    | 301  | Moved Permanently                     | Permanent redirect; update bookmarks and SEO.([Wikipedia][2])            |
| 302    | 302  | Found (Temporary Redirect)            | Temporary; may change GET/POST method.([Wikipedia][3])                   |
| 303    | 303  | See Other (Redirect using GET)        | Used after POST to avoid re-submission; always uses GET.([Wikipedia][4]) |
| 307    | 307  | Temporary Redirect (Preserves Method) | Temporary; request method unchanged (GET or POST).([Wikipedia][1])       |
| 308    | 308  | Permanent Redirect (Preserves Method) | Permanent; request method unchanged.([Wikipedia][1])                     |

[1]: https://en.wikipedia.org/wiki/URL_redirection?utm_source=chatgpt.com "URL redirection"
[2]: https://en.wikipedia.org/wiki/HTTP_301?utm_source=chatgpt.com "HTTP 301"
[3]: https://en.wikipedia.org/wiki/HTTP_302?utm_source=chatgpt.com "HTTP 302"
[4]: https://en.wikipedia.org/wiki/HTTP_303?utm_source=chatgpt.com "HTTP 303"

----

> 301 Moved Permanently — the requested resource has permanently moved to a new URL provided in the Location header.
> https://infrastructure.aws/ Redirect (HTTP 301 Status) https://aws.amazon.com/about-aws/global-infrastructure/regions_az/

The URL https://infrastructure.aws/ issues an HTTP 301 Moved Permanently redirect. This status code indicates that the requested resource has been permanently moved to a new location. The browser or client is automatically redirected to the new URL, which is typically provided in the Location header of the response.

301 Redirects are commonly used for:
 * Domain changes
 * URL restructuring
 * SEO-friendly redirection

As of the latest check, https://infrastructure.aws/ redirects to another AWS-managed page or resource, ensuring users reach the intended destination. 

----

</details></td></tr></tbody>
</table>

---

 * `504`: https://mails2abhinand.medium.com/exploiting-functional-parallelism-with-kafka-2c252160c24c
 * `301`: [top](https://medium.com/browse/top) | 301 | document / Redirect | https://medium.com/
```
Oops! Something happened to Medium.
Please try that again in a moment.
find something [interesting to read](https://medium.com/browse/top). check the [site status.](https://medium.statuspage.io/)

Gateway time-out
The web server reported a gateway time-out error.

Ray ID: a55a024a590cb540
Your IP address: 14.141.87.52
Error reference number: 504
Cloudflare Location: Chennai
```

---

```
100 Continue
101 Switching Protocols
102 Processing (WebDAV)
103 Checkpoint
```

---

> Status Code Definitions:

   Each Status-Code is described below, including a description of which method(s) it can follow and any meta information required in the response.

#### `Informational 1xx` - _The request was received, continuing process_

This class of status code indicates a provisional response, consisting only of the Status-Line and optional headers, and is terminated by an empty line. HTTP/1.0 does not define any 1xx status codes and they are not a valid response to a HTTP/1.0 request. However, they may be useful for experimental applications which are outside the scope of this specification.

---

#### `Successful 2xx` - _The request was successfully received, understood, and accepted_

This class of status code indicates that the client's request was successfully received, understood, and accepted.

```
200 OK
201 Created
202 Accepted
203 Non-Authoritative Information
204 No Content
205 Reset Content
206 Partial Content
207 Multi-Status
208 Already Reported

218 This is fine (Apache Web Server)

226 IM Used
```

---

#### `Redirection 3xx` - _Further action needs to be taken in order to complete the request_

This class of status code indicates that further action needs to be taken by the user agent in order to fulfill the request. The action required may be carried out by the user agent without interaction with the user if and only if the method used in the subsequent request is GET or HEAD. A user agent should never automatically redirect a request more than 5 times, since such redirection's usually indicate an infinite loop.

```
300 Multiple Choices
301 Moved Permanently
302 Found (Previously "Moved temporarily")
303 See Other (since HTTP/1.1)
304 Not Modified
305 Use Proxy
306 Switch Proxy
307 Temporary Redirect
308 Permanent Redirect
```

---

#### `Client Error 4xx` - _The request contains bad syntax or cannot be fulfilled_

The 4xx class of status code is intended for cases in which the client seems to have erred. If the client has not completed the request when a 4xx code is received, it should immediately cease sending data to the server. Except when responding to a HEAD request, the server should include an entity containing an explanation of the error situation, and whether it is a temporary or permanent condition. These status codes are applicable to any request method.

* 404 - Page Not Found

Source form this link [paysafe.com](https://www.paysafe.com/careers/)
```
stackoverflow.com « We're sorry, we couldn't find the page you requested.
github.com        « This is not the web page you are looking for
paysafe.com       « I'm sorry, we can't find the page you were looking for.
The page cannot be found. This may be due to a bad link, the page being moved,
or the product you selected being unavailable in your region. Our sincerest apologies.
```

```
400 Bad Request
401 Unauthorized
402 Payment Required
403 Forbidden
404 Not Found
405 Method Not Allowed
406 Not Acceptable
407 Proxy Authentication Required
408 Request Timeout
409 Conflict
410 Gone
411 Length Required
412 Precondition Failed
413 Request Entity Too Large
414 Request-URI Too Long
415 Unsupported Media Type
416 Requested Range Not Satisfiable
417 Expectation Failed
418 I'm a teapot
419 Page Expired (Laravel Framework)
420 Method Failure (Spring Framework) | Enhance Your Calm (Twitter)

421 Misdirected Request - Site `https://pool.sks-keyservers.net/` is not served on this interface
422 Unprocessable Entity
423 Locked
424 Failed Dependency

426 Upgrade Required

428 Precondition Required
429 Too Many Requests

431 Request Header Fields Too Large

440 Login Time-out

449 Retry With
450 Blocked by Windows Parental Controls (Microsoft)
451 Unavailable For Legal Reasons | Redirect

498 Invalid Token (Esri)
499 Token Required (Esri)
```

----

#### `Server Error 5xx` - _The server failed to fulfill an apparently valid request_

Response status codes beginning with the digit "5" indicate cases in which the server is aware that it has erred or is incapable of performing the request. If the client has not completed the request when a 5xx code is received, it should immediately cease sending data to the server. Except when responding to a HEAD request, the server should include an entity containing an explanation of the error situation, and whether it is a temporary or permanent condition. These response codes are applicable to any request method and there are no required header fields.

```
500 Internal Server Error
501 Not Implemented
502 Bad Gateway
503 Service Unavailable - http://www.grepcode.com/file/repository.grepcode.com/java/root/jdk/openjdk/8-b132/java/util/concurrent/Callable.java
504 Gateway Timeout
505 HTTP Version Not Supported
506 Variant Also Negotiates
507 Insufficient Storage
508 Loop Detected
509 Bandwidth Limit Exceeded (Apache Web Server/cPanel)
510 Not Extended
511 Network Authentication Required

521 Web Server Is Down
526 Invalid SSL Certificate

530 Site is frozen | Origin DNS Error

598 (Informal convention) Network read timeout error
```

----

Example: `School/Hostel person came to see. Hospital/Bank tokens`.

```
Parents came to pick his child from the school

Client(Person)                 Server(School)

1.0 Relative 1.1 Parent - Call
    1XX --->---------student S1-------------Child (S2 some body came, S1 said to me please go Child)
    2XX --->-----------------------Teacher he will come after completing the class
    3XX ---> 4th class raju ------------Teacher he is in B-Section
        <---<-4th B-Sec class raju----<--
        --->-4th B-Sec class raju--------
    4XX --->---------Nobody is their with that name in this school 
        --->---------Authenticate - Only parent can take him. 401, 406
    5XX --->---------he is in ground, not came today 503.
        --->---------it is not possible today to see, cm tomorrow 503, 509.
```


----


> What are [HTTP status codes](https://umbraco.com/knowledge-base/http-status-codes/)?

HTTP status codes are three-digit responses from the server to the browser-side request. Everyone has probably gotten the classic 404 page-not-found error. That is an HTTP client error status code and there are a lot more of them.

Status code | Meaning
-- | --
1xx Informational |  
100 | Continue
101 | Switching protocols
102 | Processing
103 | Early Hints
  |  
2xx Succesful |  
200 | OK
201 | Created
202 | Accepted
203 | Non-Authoritative Information
204 | No Content
205 | Reset Content
206 | Partial Content
207 | Multi-Status
208 | Already Reported
226 | IM Used
  |  
3xx Redirection |  
300 | Multiple Choices
301 | Moved Permanently
302 | Found (Previously "Moved Temporarily")
303 | See Other
304 | Not Modified
305 | Use Proxy
306 | Switch Proxy
307 | Temporary Redirect
308 | Permanent Redirect
  |  
4xx Client Error |  
400 | Bad Request
401 | Unauthorized
402 | Payment Required
403 | Forbidden
404 | Not Found
405 | Method Not Allowed
406 | Not Acceptable
407 | Proxy Authentication Required
408 | Request Timeout
409 | Conflict
410 | Gone
411 | Length Required
412 | Precondition Failed
413 | Payload Too Large
414 | URI Too Long
415 | Unsupported Media Type
416 | Range Not Satisfiable
417 | Expectation Failed
418 | I'm a Teapot
421 | Misdirected Request
422 | Unprocessable Entity
423 | Locked
424 | Failed Dependency
425 | Too Early
426 | Upgrade Required
428 | Precondition Required
429 | Too Many Requests
431 | Request Header Fields Too Large
451 | Unavailable For Legal Reasons
  |  
5xx Server Error |  
500 | Internal Server Error
501 | Not Implemented
502 | Bad Gateway
503 | Service Unavailable
504 | Gateway Timeout
505 | HTTP Version Not Supported
506 | Variant Also Negotiates
507 | Insufficient Storage
508 | Loop Detected
510 | Not Extended
511 | Network Authentication Required

<!--EndFragment-->
</body>
</html>Complete list of HTTP Status Codes
Status code	Meaning
[1xx Informational](https://umbraco.com/knowledge-base/http-status-codes/#1xx)	 
100	Continue
101	Switching protocols
102	Processing
103	Early Hints
 	 
[2xx Succesful](https://umbraco.com/knowledge-base/http-status-codes/#2xx)	 
200	OK
201	Created
202	Accepted
203 	Non-Authoritative Information
204	No Content
205	Reset Content
206	Partial Content
207	Multi-Status
208	Already Reported
226	IM Used
 	 
[3xx Redirection](https://umbraco.com/knowledge-base/http-status-codes/#3xx)	 
300	Multiple Choices
301	Moved Permanently
302	Found (Previously "Moved Temporarily")
303	See Other
304	Not Modified
305	Use Proxy
306	Switch Proxy
307	Temporary Redirect
308	Permanent Redirect
 	 
[4xx Client Error](https://umbraco.com/knowledge-base/http-status-codes/#4xx)	 
400	Bad Request
401	Unauthorized
402	Payment Required
403	Forbidden
404	Not Found
405	Method Not Allowed
406	Not Acceptable
407	Proxy Authentication Required
408	Request Timeout
409	Conflict
410	Gone
411	Length Required
412	Precondition Failed
413	Payload Too Large
414	URI Too Long
415	Unsupported Media Type
416	Range Not Satisfiable
417	Expectation Failed
418	I'm a Teapot
421	Misdirected Request
422	Unprocessable Entity
423	Locked
424	Failed Dependency
425	Too Early
426	Upgrade Required
428	Precondition Required
429	Too Many Requests
431	Request Header Fields Too Large
451	Unavailable For Legal Reasons
 	 
[5xx Server Error](https://umbraco.com/knowledge-base/http-status-codes/#5xx)	 
500	Internal Server Error
501	Not Implemented
502	Bad Gateway
503	Service Unavailable
504	Gateway Timeout
505	HTTP Version Not Supported
506	Variant Also Negotiates
507	Insufficient Storage
508	Loop Detected
510	Not Extended
511	Network Authentication Required