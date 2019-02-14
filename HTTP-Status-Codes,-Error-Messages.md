#### Hypertext Transfer Protocol (HTTP) response status codes. <sup>[wiki](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)</sup>

Status codes are issued by a server in response to a client's request made to the server.

> Request methods

**HTTP functions** as a request–response protocol in the client–server computing model. A web browser, for example, may be the client and an application running on a computer hosting a website may be the server. The client submits an HTTP request message to the server. The server, which provides resources such as HTML files and other content, or performs other functions on behalf of the client, returns a response message to the client. The response contains completion status information about the request and may also contain requested content in its message body.

_The [`HTTP/1.0`](https://tools.ietf.org/html/rfc1945#section-8) specification defined the **`GET, HEAD and POST`** methods and the [`HTTP/1.1`](https://tools.ietf.org/html/rfc2616#section-9) specification added five new methods: **`OPTIONS, PUT, DELETE, TRACE and CONNECT`**._ 

---

> Status Code Definitions:

   Each Status-Code is described below, including a description of which method(s) it can follow and any meta information required in the response.

#### `Informational 1xx` - _The request was received, continuing process_

This class of status code indicates a provisional response, consisting only of the Status-Line and optional headers, and is terminated by an empty line. HTTP/1.0 does not define any 1xx status codes and they are not a valid response to a HTTP/1.0 request. However, they may be useful for experimental applications which are outside the scope of this specification.

---

#### `Successful 2xx` - _The request was successfully received, understood, and accepted_

This class of status code indicates that the client's request was successfully received, understood, and accepted.

---

#### `Redirection 3xx` - _Further action needs to be taken in order to complete the request_

This class of status code indicates that further action needs to be taken by the user agent in order to fulfill the request. The action required may be carried out by the user agent without interaction with the user if and only if the method used in the subsequent request is GET or HEAD. A user agent should never automatically redirect a request more than 5 times, since such redirection's usually indicate an infinite loop.

---

#### `Client Error 4xx` - _The request contains bad syntax or cannot be fulfilled_


* 404 - Page Not Found

Form `stackoverflow.com` and `github.com`
```
We're sorry, we couldn't find the page you requested.

This is not the web page you are looking for
```
Source form this link [paysafe.com](https://www.paysafe.com/careers/)
```
I'm sorry, we can't find the page you were looking for.
The page cannot be found. This may be due to a bad link, the page being moved,
or the product you selected being unavailable in your region. Our sincerest apologies.
```

----

#### `Server Error 5xx` - _The server failed to fulfill an apparently valid request_