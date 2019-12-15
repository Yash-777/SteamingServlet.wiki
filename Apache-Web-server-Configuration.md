> [WebServer](https://www.sitepoint.com/how-to-install-apache-on-windows/)

A web server is software that listens for requests and returns data (usually a file). When you type “www.mysite.com”, the request is forwarded to a machine running web server software which returns a file back to your browser, e.g. the contents of index.html. The browser might then make further requests based on the HTML content, e.g. CSS, JavaScript, and graphic files.

Since the web server sits between your browser and the requested file, it can perform processing that is not possible by opening an HTML file directly. For example, it can parse PHP code which connects to a database and returns data.

You can use your host’s web server for testing, but uploading will become tiresome and changes could go live before they had been fully tested. What you need is a local web server installation.

> [How to install & configure Apache on a Windows server](https://mid.as/kb/00143/install-configure-apache-on-windows)

Tomcat Application Server:
 * Redirection can be done form the application
 * Single App Server domian/app
 * Static Files and Applications
   * `D:\Yash\Apache Server\apache-tomcat-8.0.32\webapps\ROOT\tomcat.gif`
   * `http://localhost:8080/tomcat.gif`

Apache Web Server: [`Apache Lounge`](https://www.apachelounge.com/download/) [2.4.41](https://www.apachelounge.com/download/VS16/binaries/httpd-2.4.41-win64-VS16.zip)
 * Redirection can be done form the server
 * Can Navigate to Multiple App Servers domain/tomcat1/app, domain/tomcat2/app
 * Only Static files
   * `D:\Yash\Apache Server\httpd-2.4.41-win64-VS16\Apache24\htdocs\index.html`
   * `http://localhost:80/index.html`

---

#### [Redirect URLs with the Apache Web Server](https://www.linode.com/docs/web-servers/apache-tips-and-tricks/redirect-urls-with-the-apache-web-server/)

> [Redirect Directive](https://httpd.apache.org/docs/current/mod/mod_alias.html#redirect) `Redirect [status] [URL-path] URL`

The Redirect directives are used to instruct clients to make a new request with a different URL. They are often used when a resource has moved to a new location.

Then any request beginning with URL-path will return a redirect request to the client at the location of the target URL. Additional path information beyond the matched URL-path will be appended to the target URL.

```bat
#With Redirect
Redirect "/docs/" "http://new.example.com/docs/"

# Redirect to a URL on a different host
Redirect "/service" "http://foo2.example.com/service"

# Redirect to a URL on the same host
Redirect "/one" "/two"

# 
Redirect permanent "/one" "http://example.com/two"
Redirect 303 "/three" "http://example.com/other"
```

> RedirectMatch Directive `RedirectMatch [status] regex URL`

```
# A request for http://www.example.com/avatar.jpg will be redirected to http://static.example.com/avatar.jpg
RedirectMatch (.*)\.jpg$ http://static.example.com$1.jpg

#With RedirectMatch
RedirectMatch "^/docs/(.*)" "http://new.example.com/docs/$1"
```

```
<VirtualHost *:80>
  ServerName undesired.example.com
  ServerAlias example.com notthis.example.com
  UseCanonicalName on

  Redirect "/" "http://www.example.com/"
</VirtualHost>
 
# REQUEST_METHOD, SERVER_PROTOCOL, HTTP_HOST, SERVER_PORT, REQUEST_URI, QUERY_STRING, HTTP_USER_AGENT
<If "%{HTTP_HOST} != 'www.example.com'">
    Redirect "/" "http://www.example.com/"
</If>

<If "%{SERVER_PROTOCOL} != 'HTTPS'">
    Redirect "/admin/" "https://www.example.com/admin/"
</If>

<If "%{REQUEST_URI} != 'HTTPS'">
    Redirect "/admin/" "https://www.example.com/admin/"
</If>
```

> [Variables](https://httpd.apache.org/docs/current/expr.html#vars)
The expression parser provides a number of variables of the form %{HTTP_HOST}. Note that the value of a variable may depend on the phase of the request processing in which it is evaluated.

```
REQUEST_METHOD    [GET/POST]
SERVER_PROTOCOL   [HTTP/HTTPS]
HTTP_HOST         [www.example.com]
SERVER_PORT       [80,443,8080]
REQUEST_URI       [The path part of the request's URI]
QUERY_STRING      [?x=a&y=b]
HTTP_USER_AGENT   ["^Mozilla/3.*"]
```

> Apache Configuration for HTTPS Redirection

[Example](https://geekflare.com/http-to-https-redirection/): Ensure `mod_rewrite.so` module is loaded


To configure the redirects, add the following redirect rule either to the Apache config file if you have access to it, or to the .htaccess in the root of your site:
```
LoadModule rewrite_module modules/mod_rewrite.so

RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}

RewriteCond %{HTTPS} off [OR]
RewriteCond %{HTTP_HOST} ^www\. [NC]
RewriteCond %{HTTP_HOST} ^(?:www\.)?(.+)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,NE,R=301]
```

All these tokens are joined together, and represents the final redirect URI. Finally, [we append 3 flags](https://simonecarletti.com/blog/2016/08/redirect-domain-http-https-www-apache/):

 * NE to not escape special characters
 * R=301 to use the HTTP 301 redirect status
 * L to stop processing other rules, and redirect immediately

If the Redirect directive is used within a <Location> or <LocationMatch> section with the URL-path omitted, then the URL parameter will be interpreted using expression syntax.

This syntax is available in Apache 2.4.19 and later.

```
Redirect 303 "/three" "http://example.com/other"

<Location "/one">
    Redirect permanent "http://example.com/two"
</Location>
<Location "/three">
    Redirect 303 "http://example.com/other"
</Location>
```

----

> [Canonical Host names](https://httpd.apache.org/docs/2.4/rewrite/remapping.html#canonicalhost) with [Redirect](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#redirect) Directive <sup>[vhost examples](https://httpd.apache.org/docs/trunk/vhosts/examples.html)</sup>

WebServer Location Base Loation: {ServerPath} = `D:\Yash\Apache Server\httpd-2.4.41-win64-VS16\Apache24#`

> Step 1: Load Virtual hosts Configuration file from `{ServerPath}/conf/httpd.conf` file by Including it.

```conf
# Virtual hosts
#Include conf/extra/httpd-vhosts.conf # Default
Include conf/extra/httpd-vhosts.conf
```

> Step 2: Add Redirection information in `{ServerPath}/conf/extra/httpd-vhosts.conf`

```html
<VirtualHost *:80>
    ServerName localhost
    Redirect "/redirect" "http://localhost/redirection.html"
</VirtualHost>

# {ServerPath}\htdocs\app\index.html - app folder is created in htdocs
# Write - http://localhost/app/ « http://localhost:8080/tomcat.gif
# Wrong - http://localhost/app/INDEX.HTML « http://localhost:8080/tomcat.gifINDEX.HTML
<VirtualHost *:80>
    ServerName localhost
    Redirect "/app/" "http://localhost:8080/tomcat.gif"
</VirtualHost>
```

> Step 3: Create Static file as `{ServerPath}/htdocs/redirection.html`. With following content
> `WebServer/htdocs - same as - Tomcat/webapps/Root`

```html
<html><body>
  <h1>Please use CLOUD environment</h1>
</body></html>
```

 * [Link](https://serverfault.com/questions/941090/how-to-exclude-rewritemap-if-request-uri-is-not-found)