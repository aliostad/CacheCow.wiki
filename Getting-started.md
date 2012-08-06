### CacheCow.Server

1) Create an ASP.NET Web API project

2) Use Visual Studio's Package Manager to download and add reference to CacheCow.Server NuGet package.

`PM> Install-package CacheCow.Server`

3) Add CachingHandler as a message handler:

`GlobalConfiguration.Configuration.MessageHandlers.Add(new CachingHandler());`

### CacheCow.Client

1) Create a WPF, windows forms or Console project

2) Use Visual Studio's Package Manager to download and add reference to CacheCow.Client NuGet package.

`PM> Install-package CacheCow.Server`

3) Add CachingHandler as a message handler:

`var client = new HttpClient(new CachingHandler()
                    {
                        InnerHandler = new HttpClientHandler()
                    }
 );`