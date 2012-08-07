### CacheCow.Server

1) Create an ASP.NET Web API project

2) Use Visual Studio's Package Manager to download and add reference to CacheCow.Server NuGet package.

`PM> Install-package CacheCow.Server`

3) Add CachingHandler as a message handler:

`GlobalConfiguration.Configuration.MessageHandlers.Add(new CachingHandler());`

### CacheCow.Client

1) Create a WPF, windows forms or Console project

2) Use Visual Studio's Package Manager to download and add reference to CacheCow.Client NuGet package.

`PM> Install-package CacheCow.Client`

3) Add CachingHandler as a message handler:

`var client = new HttpClient(new CachingHandler()
                    {
                        InnerHandler = new HttpClientHandler()
                    }
 );`

### CacheCow.Server.EntityTagStore.SqlServer

1) In your ASP.NET Web API that you use CacheCow.Server, use NuGet to get the package

`PM> Install-Package CacheCow.Server.EntityTagStore.SqlServer`

2) Browse to  <project root>\packages\CacheCow.Server.EntityTagStore.SqlServer.0.1.0\scripts and use script.sql and run it against your database

3) Pass an instance of SqlServerEntityTagStore when adding CachingHandler to message handlers:

`GlobalConfiguration.Configuration.MessageHandlers.Add(
 new CachingHandler(new SqlServerEntityTagStore()));`

4) In your web.config define a connection string with name "EntityTagStore" and set up parameters