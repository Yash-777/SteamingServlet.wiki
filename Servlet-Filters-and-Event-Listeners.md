#### [Servlet Filters and Event Listeners](https://docs.oracle.com/cd/B14099_19/web.1012/b14017/filters.htm)

##### Servlet Filters
Servlet filters are used for preprocessing Web application requests and postprocessing responses, as described in the following sections:

![](https://docs.oracle.com/cd/B14099_19/web.1012/b14017/img/invfilt.gif)

```xml
  <!-- Filter Example 2 -->
  <filter> 
    <filter-name>message</filter-name>
    <filter-class>com.acme.filter.MessageFilter</filter-class>
    <init-param> 
      <param-name>message</param-name>
      <param-value>A message for you!</param-value> 
    </init-param> 
  </filter> 
  <filter-mapping> 
    <filter-name>message</filter-name>
    <url-pattern>/filter2.jsp</url-pattern> 
  </filter-mapping> 
  <!-- end Filter Example 2 -->
```
