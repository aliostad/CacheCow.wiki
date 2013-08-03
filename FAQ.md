* **What is CacheCow?**
CacheCow implements HTTP caching defined in HTTP spec for ASP.NET Web API, so you do not have to. It can be used on the client (similar to browser caching) or server independently and can use different storage mechanisms.

* **Why do I need it?**  
You don't. Caching is an optional feature in HTTP but if you are working on a scalable system, you should consider taking advantage of caching. CacheCow looks after the caching side for you.

* **What is the Server use case**?
If you use ASP.NET Web API on server side and need caching.

* **What is the Client use case**?
If you are using `System.Net.Http.HttpClient` and need client caching (similar to browser).

* **How difficult is using CacheCow**
Adding CacheCow to your client or server side code should be a *couple of lines of code*. Then you can fine-tune it to your heart's content.

* **What is the learning curve like?**
We would like to think none. By using CacheCow, you start focusing on your business problem and leave the caching to CacheCow.

* **What is the relationship with WebApiContrib CachingHandler?**
WebApiContrib's caching is a minimal implementation that can be useful for small-medium scale server-side ASP.NET Web API. If that is good enough for you then use it otherwise use CacheCow.

* **What about ASP.NET Output Cache?**
That is completely a different concept: this is explained [here](http://byterot.blogspot.co.uk/2013/03/cachecow-series-getting-started-caching-basics-asp-net-web-api.html).

