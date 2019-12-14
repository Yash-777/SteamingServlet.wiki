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

 * [Link](https://serverfault.com/questions/941090/how-to-exclude-rewritemap-if-request-uri-is-not-found)