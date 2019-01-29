#### Java Servlet Specification [`3.1`](https://javaee.github.io/servlet-spec/downloads/servlet-3.1/Final/servlet-3_1-final.pdf)

> Call we call destroy() inside service() « What will happen?

Yes, we can call destroy() from the service() « It will execute the code inside destroy() method, but it will not dispose the servlet object. **Servlet get instantiated, disposed by the container.**

---

A servlet is managed through a well defined life cycle that defines how it is loaded
and instantiated, is initialized, handles requests from clients, and is taken out of
service. This life cycle is expressed in the API by the **`init, service, and destroy`**
methods of the javax.servlet.Servlet interface that all servlets must implement
directly or indirectly through the GenericServlet or HttpServlet abstract classes.

```java
@WebServlet("/lifecycle/http")
public class HttpReq extends HttpServlet {
    private static final long serialVersionUID = 1L;
    public HttpReq() {
        super(); // Default call to parent constructor.
        System.out.println("Object Created...");
    }
   
    @Override
    public void init() throws ServletException {
        getCurrentStack(Thread.currentThread().getStackTrace());
    }
    @Override
    public void destroy() {
        getCurrentStack(Thread.currentThread().getStackTrace());
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        System.out.println("===== ----- ----- =====");
        getCurrentStack(Thread.currentThread().getStackTrace());
        
        response.getWriter().append("Served at: ").append(request.getContextPath());
        destroy();
    }

    public void getCurrentStack(StackTraceElement e[]) {
        boolean doNext = false;
        for (StackTraceElement s : e) {
            if (doNext) {
                System.out.format("Stack Trace [C:M]:[%s:%s()]\n",s.getClassName(), s.getMethodName());
            }
            doNext = s.getMethodName().equals("getStackTrace");
        }
    }
}
```

Requests to a Container: `http://127.0.0.1:8080/SteamingServlet/lifecycle/http`

```cmd
Object Created...
Stack Trace [C:M]:[com.github.servlet.HttpReq:init()]
===== ----- ----- =====
Stack Trace [C:M]:[com.github.servlet.HttpReq:doGet()]
Stack Trace [C:M]:[com.github.servlet.HttpReq:destroy()]
===== ----- ----- =====
Stack Trace [C:M]:[com.github.servlet.HttpReq:doGet()]
Stack Trace [C:M]:[com.github.servlet.HttpReq:destroy()]

Jan 29, 2019 5:16:52 PM org.apache.catalina.core.StandardContext reload
INFO: Reloading Context with name [/SteamingServlet] has started

Stack Trace [C:M]:[com.github.servlet.HttpReq:destroy()]
```

#### End of Service
The servlet container is not required to keep a servlet loaded for any particular
period of time. A servlet instance may be kept active in a servlet container for a
period of milliseconds, for the lifetime of the servlet container (which could be a
number of days, months, or years), or any amount of time in between.

When the servlet container determines that a servlet should be removed from
service, it calls the destroy method of the Servlet interface to allow the servlet to
release any resources it is using and save any persistent state. For example, the
container may do this when it wants to conserve memory resources, or when it is
being shut down.

Before the servlet container calls the destroy method, it must allow any threads that
are currently running in the service method of the servlet to complete execution, or
exceed a server-defined time limit.

Once the destroy method is called on a servlet instance, the container may not route
other requests to that instance of the servlet. If the container needs to enable the
servlet again, it must do so with a new instance of the servlet’s class.

After the destroy method completes, the servlet container must release the servlet
instance so that it is eligible for garbage collection

----

Tomcat Application Server: `servlet-api.jar`.

```java
public abstract interface Servlet {
  public abstract void init(ServletConfig paramServletConfig) throws ServletException;
  
  public abstract ServletConfig getServletConfig();
  
  public abstract void service(ServletRequest paramServletRequest, ServletResponse paramServletResponse)
    throws ServletException, IOException;
  
  public abstract String getServletInfo();
  
  public abstract void destroy();
}

public abstract class GenericServlet implements Servlet, ServletConfig, Serializable {
  private static final long serialVersionUID = 1L;
  private transient ServletConfig config;
  
  public void destroy() {}
  
  public String getInitParameter(String name) {
    return getServletConfig().getInitParameter(name);
  }
  
  public Enumeration<String> getInitParameterNames() {
    return getServletConfig().getInitParameterNames();
  }
  
  public ServletConfig getServletConfig() {
    return this.config;
  }
  
  public ServletContext getServletContext() {
    return getServletConfig().getServletContext();
  }
  
  public String getServletInfo() {
    return "";
  }
  
  public void init(ServletConfig config) throws ServletException {
    this.config = config;
    init();
  }
  
  public void init() throws ServletException {}
  
  public abstract void service(ServletRequest req, ServletResponse res) throws ServletException, IOException;
  
  public String getServletName() {
    return this.config.getServletName();
  }
}

public abstract class HttpServlet extends GenericServlet {

  public void service(ServletRequest req, ServletResponse res) throws ServletException, IOException {
    HttpServletRequest request;
    HttpServletResponse response;
    try {
      request = (HttpServletRequest)req;
      response = (HttpServletResponse)res;
    } catch (ClassCastException e) {
      throw new ServletException("non-HTTP request or response");
    }
    service(request, response);
  }
  
  protected void service(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
    String method = req.getMethod();
	// Based on Method (method.equals("GET"))
    if (method.equals("GET")) doGet(req, resp);
    else if (method.equals("POST")) doPost(req, resp);
    // ...
    else {
	  String errMsg = lStrings.getString("http.method_not_implemented");
      Object[] errArgs = new Object[1];
      errArgs[0] = method;
      errMsg = MessageFormat.format(errMsg, errArgs);
      
      resp.sendError(501, errMsg);
    }
  }
}
```