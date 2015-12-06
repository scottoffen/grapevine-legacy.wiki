## The Simplest Example ##

The `RESTServer` has a [named and optional argument](http://msdn.microsoft.com/en-us/library/dd264739.aspx) constructor. Every argument is named (duh), and every argument is optional. Pass it something, or pass it nothing. For now, let's pass it nothing. By default, it will listen for incoming traffic at [http://localhost:1234](http://localhost:1234). All you have to do is create an instance of it, call its `Start()` method when you want it to start, and call its `Stop()` method when you are done. 

To get started:

1. Fire up a fresh [Console Application](http://msdn.microsoft.com/en-us/library/k1sx6ed2.aspx) - [but don't include the word 'grapevine' in your project name](https://github.com/scottoffen/Grapevine/issues/25)
2. Add a reference to Grapevine
3. Make this your `Main()` method:

```c#
static void Main(string[] args)
{
    var server = new RESTServer();
	server.Start();

	while (server.IsListening)
	{
		Thread.Sleep(300);
	}

	// This little tidbit will keep your console open after the server
	// stops until you explicitly close it by pressing the enter key
    Console.WriteLine("Press Enter to Continue...");
    Console.ReadLine();
}
```

Run this little app and then open a browser and point it to [http://localhost:1234](http://localhost:1234). You should see the default *404 Not Found* error, because you haven't defined any resources or routes yet.

>Did you get a `System.Net.HttpListenerException` with the message: *The process cannot access the file because it is being used by another process*? That just means you already have something on your system running on port 1234. See the section below on configuring your `RESTServer` to use a different port, and that should resolve your issues.

### Responding to Requests With Data ###

To map an incoming HTTP method and URL to a method in your project, you must first create a **sealed** class that extends `RESTResource`.  The methods in your class that should have traffic routed to them need to be decorated with the `RESTRoute` attribute.

```c#
public sealed class MyResource : RESTResource
{
    [RESTRoute]
    public void HandleAllGetRequests(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "GET is a success!");
	}
}
```

`RESTResource` provides a number of methods (such as `SendTextResponse()`) to assist you in returning data in the response, as well as direct access to the instance of the `RESTServer` that is handling the request (via the public `Server` property).

The `RESTRoute` attribute defines two things about the traffic this method should handle:

1. **Method** : The HTTP method on the request (Use the `HttpMethod` enum provided by Grapevine). If not provided, defaults to `HttpMethod.GET`.

2. **PathInfo** : A string [regular expression](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx) pattern that will be used to on the `Request.RawUrl` property to find a suitable matching method. If not provided, defaults to `/^.*$/`.

The method must also take a single argument - an [`HttpListenerContext`](http://msdn.microsoft.com/en-us/library/system.net.httplistenercontext(v=vs.110).aspx) object - which can be used to get data from the request and send the response.

In the example above, since we specified neither of these, all incoming GET traffic - regardless of the rest of the URL - will be routed to our `HandleAllGetRequests()` method.

You can combine multiple route decorations to route different kinds of traffic to the same method.

```c#
public sealed class MyResource : RESTResource
{
    [RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/foo/\d+$")]
    [RESTRoute(Method = HttpMethod.POST, PathInfo = @"^/bar/\D+$")]
    public void HandleFooBarRequests(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "foo bar is a success!");
	}

    [RESTRoute]
    public void HandleAllGetRequests(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "GET is a success!");
	}
}
```

Now all GET traffic to `/foo/[some numeric value]` **and** all POST traffic to `/bar/[some non-numeric value]` will be handled by `HandleFooBarRequests()` method, and all remaining GET traffic will continue to be handled by `HandleAllGetRequests()`.

>**TESTING DURING DEVELOPMENT:** There are lots of ways to send traffic to your server during development. Use a browser - a GET request can be sent using the address bar, or you can create a client using AJAX - or use the `RESTClient` included in Grapevine. Our preferred method to test REST services while they are being developed is the [Postman Chrome extension](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm/details?hl=en). It's simple, flexible, free and open source - just like Grapevine.

You can also have plenty of methods in the class that don't have the `RESTRoute` attribute, and you'll have full access to them at run-time. You don't even have to inherit from `RESTResource` directly - as long as it is in your inheritance chain - but only `RESTRoute` methods defined in the sealed, concrete class will have traffic routed to them.

### Responding to Requests With Files  ###

If a GET request comes up empty when looking for a method to match it's URL (which, because of our `HandleAllGetRequests()` method, won't ever happen in our exmple - we'll have to nix that), the `RESTServer` will look in the folder defined by the `WebRoot` public property to see if there is a file at that location. If so, it returns it.

>By default, the `WebRoot` propery is defined as a directory named `webroot` in the same directory as the calling assembly.

If you want to return files from within your `RESTRoute` decorated methods, use the handy `SendFileResponse()` method provided by `RESTResource`. 

### Stopping The Server Remotely ###

One handy trick you can use is to shut down the server remotely. To do this, use this handy method (or something like it):

```c#
[RESTRoute(Method = HttpMethod.DELETE, PathInfo = @"^/shutdown$")]
public void HandleShutDownRequests(HttpListenerContext context)
{
	this.SendTextResponse(context, "shutting down");
	this.Server.Stop();
}
```

You can use a different `PathInfo` pattern or `HttpMethod` to capture the desired traffic, but you get the idea.

## Configuring RESTServer ##

The RESTServer constructor allows you to do all the configuration you want using named arguments. You can also change any of the public properties after you instantiate the server.

>Be aware that attempting to change the `Host`, `Port`, `Protocol` or `MaxThreads` public properties while the `IsListening` property is `true` (indicating that the server is running) will cause a `ServerStateException` to be thrown.

If you want an option to modify the configuration of your server from a external configuration file, check out the `Grapevine.Server.Config` class. Write your own method to serialize and deserialize the data in your choice of formats.

### Config and JSON ###

Here's an example using JSON and [Json.NET](http://james.newtonking.com/json) :

```c#
public class ServerConfig : Grapevine.Server.Config
{
    public ServerConfig() : base() { }

    [JsonIgnore]
    public string Filename { get; set; }

    public void Save(string filename = null)
    {
        try
        {
            if (object.ReferenceEquals(filename, null))
            {
                filename = (object.ReferenceEquals(this.Filename, null)) ? GetDefaultFile() : this.Filename;
            }
            this.Filename = filename;

            File.WriteAllText(filename, JsonConvert.SerializeObject(this, Formatting.Indented));
        }
        catch { }
    }

    public static ServerConfig Load(string filename = null)
    {
        try
        {
            filename = (object.ReferenceEquals(filename, null)) ? GetDefaultFile() : filename;

            var json = LoadJson(filename);
            if (!object.ReferenceEquals(json, null))
            {
                ServerConfig config = JsonConvert.DeserializeObject<ServerConfig>(json);
                config.Filename = filename;
                return config;
            }
        }
        catch { }

        return null;
    }

    private static string LoadJson(string filename)
    {
        string data = null;

        try
        {
            StreamReader reader = new StreamReader(filename);
            data = reader.ReadToEnd();
            reader.Close();
        }
        catch (Exception) { }

        return data;
    }

    private static string GetDefaultFile()
    {
        return Path.Combine(new[] { Path.GetDirectoryName(Assembly.GetCallingAssembly().Location), "config.json" });
    }
}
```

### Intercepting Start and Stop ###

It's not uncommon to want to perform additional steps either before or after the server starts or stops - such as managing database connections, etc. For that, there are six (6) `ToggleServerHandler` [delegates](http://msdn.microsoft.com/en-us/library/ms173171.aspx) provided:

- `OnStart`
- `OnBeforeStart`
- `OnAfterStart`
- `OnStop`
- `OnBeforeStop`
- `OnAfterStop`

>`OnStart` and `OnStop` are synonyms for `OnAfterStart` and `OnAfterStop`, respectively.

Assign methods to those delegates - all of which should take no arguments and return void - and they will be fired either before or after the server starts or stop (as their name would imply).

>Note that even if the `OnBefore*` delegate throws an exception, the action to start or stop the server will still occur.  The exception will be supressed and logged.

**Example**

```c#
public void OnStart()
{
	// do your on start stuff here
}
...
var server = new RESTServer();
server.OnStart = new ToggleServerHandler(this.OnStart);
```

## Running Multiple Servers ##

An instance of `RESTServer` will only listen on a single protocol/host/port combination. Yes, you *can* set the `Host` property to "*", but that only changes the limitation to a single protocol/port combination.

*However, you can run multiple server instances simultaneously!*

### Using a RESTCluster ###

A helpful class to consider for this purpose is `RESTCluster`. It's a simple container that allows you manage all your instaces of `RESTServer` (or instances of classes that extend `RESTServer`) using a single variable.

```c#
var cluster = new RESTCluster();

cluster.Add("mylabel1", new RESTServer(port="1111"));
cluster.Add("mylabel3", new RESTServer(port="3333"));

cluster.Remove("mylabel3");

cluster.StartAll();
cluster.Add("mylabel2", new RESTServer(port="2222"));
...
cluster.StopAll()
```

>Adding a new server after calling `StartAll()` will automatically start the server,and removing a server (at any time) will automatically stop the server.

## Scoping RESTResource ##

In a multi-server configuration, you might want segregate and/or share functionality between servers listening at different base URLs. By default, all functionality is shared. Segregation occurs at the `RESTResource` level, and is done using the `RESTScope` attribute, which contains a `BaseUrl` property. To limit functionality to a specific `RESTServer`, set the `BaseUrl` property to match the `BaseUrl` property of that `RESTServer`. `BaseUrl` defaults to "*", which means it will be available to all servers.

**Example**

Consider this previous `RESTCluster` example with two `RESTServer` instances. The following set of `RESTResource` classes demonstrate how routes would be segregated or shared between them. 

```c#
public sealed class ResourceA : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/a$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource A works at all existing and future endpoints");
	}
}

[RESTScope]
public sealed class ResourceB : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/b$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource B works at all existing and future endpoints");
	}
}

[RESTScope(BaseUrl="*")]
public sealed class ResourceC : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/c$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource C works at all existing and future endpoints");
	}
}

[RESTScope(BaseUrl="http://localhost:1111")]
public sealed class ResourceD : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/d$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource D limited to http://localhost:1111");
	}
}

[RESTScope(BaseUrl="http://localhost:2222")]
public sealed class ResourceE : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/e$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource E limited to http://localhost:2222");
	}
}

[RESTScope(BaseUrl="http://localhozt:1234")]
public sealed class ResourceF : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/f$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource F limited to (nonexistent) http://localhost:1234");
	}
}

[RESTScope(BaseUrl="http://localhost:1111")]
[RESTScope(BaseUrl="http://localhost:2222")]
public sealed class ResourceG : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/g$")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Resource limited http://localhost:1111 and http://localhost:2222, but not future endpoints.");
	}
}
```

## Scoping RESTRoute ##

It can be all to easy to unintentionally overshadow routes with another route using a less-specific regular expression. This has to do with the way that routes are discovered by `RESTServer`.

**Example**

```c#
public sealed class MyResource : RESTResource
{
	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource")]
	public void MyGetResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "Everything resource gets caught here.");
	}

	[RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/resource/list$")]
	public void MyGetListResponder(HttpListenerContext context)
	{
		this.SendTextResponse(context, "You will never see me, even if you call me explicitly!");
	}
}
``` 

Because the first method in the class catches all GET traffic to anything that begins with `/resource`, that method will always be used, even when sending a request to `/resource/list`. *Switch the order of the methods in the class to resolve this issue.*

**Following a few good practices can prevent future headaches.**

1. All `RESTRoutes` in a single `RESTResource` should share a common, unique prefix not used in any other `RESTResource`. For example, put all routes that begin with `/user` in one resource, and all the routes that begin with `/search` in another.  While not required, this simple practice not only makes it easy to keep track of your routes, but also ensures you don't trample over other resources.

2. Group `RESTRoute` methods in a single resource by `HttpMethod`. I like to start with GET and end with DELETE, stuffing everything else somewhere in between, but figure out what works best for you and be consistent.

3. Order `RESTRoute` methods of the same `HttpMethod` by most restrictive regular expressions first, and work your way towards the less restrictive, catch-all regular expressions.

4. It is not *recommended* to mix routes with different `HttpMethod` types or vastly-different regular expressions on the same method. Yes, it can be done - and there are cases where this might even be desireable - but it can also become confusing quickly. *You've been warned!*

5. Be aware of regular expressions that might overshadow a directory structure you are trying to make accessible. If you are trying to serve up images out of a `[webroot]/images` directory, creating a route that responds to GET requests using the regexp pattern `@"/images/.+$"` will make automatically serving up those files impossible. If, on the other hand, you wanted to manipulate the images before serving them or provide a default image for any missing image, then this would be the right way to do it.

## Explore ##

Additional advanced functionality not covered here is also available!

- Serve files from anywhere on your computer! Simply change the `WebRoot` property to point to a folder on your system - remember to provide an absolute path!

- Tap into the built-in `EventLogger` static class to record notable events (like failures!) in the system event logs

- Customize your 404 and 500 error messages by extending `RESTResource` and overriding the `NotFound()` and `InternalServerError()` methods, respectively

- Send response data in the format of your choice. Extend `RESTResource` to provide response helpers to serialize data according to your needs. You can even key off the `Accepts` request header to support dynamic data serialization!

With an embedded REST server in your application, the possibilities are endless!