
#### Request Throughput <sup>[Blazemeter](https://www.blazemeter.com/blog/what-relationship-between-users-and-hits-second)</sup>

**Throughput**: This is the number of requests that are successfully executed/serviced per unit of time. This means that your server is capable of successfully executing (accepted, processed and responded properly) that many number of requests per unit of time.

To keep the math simple, if a server receives 60 requests over the course of one minute, the throughput is one request per second. If it receives 120 requests in one minute, it's throughput is two requests per second.

**Hits per second**: This is the load with which the server is being hit. It means x number of hits are sent to the server every second.

---

#### Synchronous and asynchronous requests <sup>[apache.org](https://usergrid.apache.org/docs/introduction/async-vs-sync.html)</sup>

The gateway supports both synchronous and asynchronous responses to incoming requests.

A synchronous response returns to the client in the same HTTP connection as the request. With asynchronous responses, a client can send multiple requests and receive the responses in subsequent connections. <sup>[developer.intacct.com](https://developer.intacct.com/web-services/sync-vs-async/#:~:text=A%20synchronous%20response%20returns%20to,the%20responses%20in%20subsequent%20connections.)</sup>

By default, responses from the gateway are synchronous. If you want asynchronous responses, some additional steps are required.

|  Synchronous | Asynchronous |
| :-- | :-- |
| If an API call is synchronous, it means that code execution will block (or wait) for the API call to return before continuing. This means that until a response is returned by the API, your application will not execute any further, which could be perceived by the user as latency or performance lag in your app. Making an API call synchronously can be beneficial, however, if there if code in your app that will only execute properly once the API response is received. | Asynchronous calls do not block (or wait) for the API call to return from the server. Execution continues on in your program, and when the call returns from the server, a “callback” function is executed. For example, in the following code using the Usergrid JavScript SDK, the function called dogCreateCallback will be called when the create dog API call returns from the server. Meanwhile, execution will continue: |
| ![](https://developer.intacct.com/images/web-services/synchronous.png) | ![](https://developer.intacct.com/images/web-services/asynchronous.png) |

---

#### Scaling
Scaling is growing an infrastructure (compute, storage, networking) larger so that the applications riding on that infrastructure can serve more people at a time. When architects talk about the ability of an infrastructure design to scale, we mean that the design as conceived is able to grow larger over time without a wholesale replacement. The terms “scale up” and “scale out” refer to the way in which the infrastructure is grown.

> [Scaling Azure App Services](https://www.azurebarry.com/how-to-autoscale-azure-app-services-cloud-services/)

**Scaling up** = making a **`component bigger or faster`** so that it can **`handle more load`**. [1GB to 3GB Single Service]<br />
**Scaling out** = adding **`more components`** in parallel to **`spread out a load`**. [1GB, 1GB, 1GB Parallel Multi Service]

![](https://www.azurebarry.com/content/images/2017/03/1.png)



![](https://image.slidesharecdn.com/pydatalondon2016-160508163627/95/scaling-pydata-up-and-out-2-638.jpg?cb=1462725829)