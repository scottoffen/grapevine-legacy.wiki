`RestServer` is an abstract class, and therefore must be extended in order to be used. The example below creates a class called `ExampleServer` that extends `RestServer`. We'll also cover the use of the [`RestRoute`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestRoute.cs) method attributes to route traffic through your server.

## Extending RestServer ##

### ExampleServer Class ###
```C#
using System.Net;
using Grapevine;

namespace SampleServer
{
    class ExampleServer : RestServer
    {
	}
}
```

You now have a server that will always return a 404 error!  But before we remedy that by adding routes, let's talk about how to start and stop your server.

### SampleServer Class ###

For the purposes of this example, our server is going to be the only thing running in our console application.  In reality, that won't likely ever be the case - although it could! - but it makes for easy examples.

```C#
using System.Threading;

namespace SampleServer
{
    class Program
    {
    	static void Main(string[] args)
    	{
            var server  = new ExampleServer();
        	server.Start();

			while (server.IsListening)
			{
				Thread.Sleep(300);
			}

	        server.Stop();

			// This little tidbit will keep your console open until you explicitly
			// close it or hit the enter key
            Console.WriteLine("Press Any Key to Continue...");
	        Console.ReadLine();
	    }
	}
}
```

By default, this server is listening for traffic on `http://localhost:1234`, and will use a maximum of 5 threads to manage incoming traffic.  You can change these defaults at any time as long as the server isn't running when you attempt the change.

```C#
static void Main(string[] args)
{
	var server  = new ExampleServer("*", "5555", 25); // changed at instatiation

	server.Host       = "127.0.0.1"; // changed via public properties
	server.Port       = "6565";      // changed via public properties
	server.MaxThreads = 24;          // changed via public properties

	// Once the server starts, trying to change those properties will throw
	// a ServerStateException
	server.Start();

	server.Host = "localhost"; // throws a ServerStateException!

	while (server.IsListening)
	{
		Thread.Sleep(300);
	}

	// But as soon as the server stops, changes can be made again
	server.Stop();

	server.Host = "localhost"; // No problem, dewd.

	Console.WriteLine("Press Any Key to Continue...");
	Console.ReadLine();
}
```

For ease of use, there are [multiple constructors](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestServer.cs#L39 "Check them out here!") you can use to override only some of the values at start up.

>The constructor will also take the location of the web root directory as a parameter, but we'll cover that later.

## Creating Routes ##

Going back to our `ExampleServer` class, let's add a few routes so that we can respond to specific requests. We do that by adding the [`RestRoute`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestRoute.cs) attribute to the method.

```C#
namespace SampleServer
{
    class ExampleServer : RestServer
    {
        [RestRoute(Method = HttpMethod.GET, PathInfo = @"^/foo/\d+$")]
	    public void HandleFoo(HttpListenerContext context)
	    {
        	this.SendTextResponse(context, "Foo is a success!");
    	}
	}
}
```

The `RestRoute` attribute has two properties, `Method` and `PathInfo`.

- **Method** is of type [`HttpMethod`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/HttpMethod.cs), which is an Enum that contains *GET*, *POST*, *PUT*, *DELETE* and other common HTTP methods.  It defaults to `HttpMethod.GET`.

- **PathInfo** is a regular expression pattern string. In the example above, this method will have all traffic routed to it that matches `/foo/[some number]`.  If you need regular expression primer, check out this [quick reference](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx). It defaults to the asterisk (*), or everything and nothing.

### Multiple Routes to a Single Method ###

Your can have multiple routes lead to a single method simply by adding multiple sets of attributes.

```C#
class ExampleServer : RestServer
{
    [RestRoute(Method = HttpMethod.GET, PathInfo = @"^/foo/\d+$")]
	[RestRoute(Method = HttpMethod.POST, PathInfo = @"^/bar/\D+$")]
    public void HandleFoo(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "Foo is a success!");
	}
}
```

And this method will now have all GET traffic routed to it that matches `/foo/[some numeric value]` and all POST traffic that matches `/bar/[some non-numeric value]`.

### Overshadowing Routes ###

Routes are discovered in the order that they appear in your class, so care must be taken not to overshadow a desired route.  Consider the following two routes:

```C#
class ExampleServer : RestServer
{
    [RestRoute(Method = HttpMethod.GET)]
    public void HandleAllGets(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "You will never see foo!");
	}

    [RestRoute(Method = HttpMethod.GET, PathInfo = @"^/foo/\d+$")]
    public void HandleFoo(HttpListenerContext context)
    {
    	this.SendTextResponse(context, "Foo is a success!");
	}
}
```

Our method `HandleAllGets` shows up in the class before the `HandleFoo` method, and takes all traffic that uses the GET method regardless of the value of `PathInfo`.  As a result, `HandleFoo` will never get called, because `HandleAllGets` will intercept the message first.

The simple solution is to change the order of the two methods in the class, and then `HandleFoo` will handle foo as before, and `HandleAllGets` will handle all other GET requests.

### Overriding Routes ###

Sometimes it can be [desirable to extend classes that extend the `RestServer`](https://github.com/scottoffen/Grapevine/wiki/Getting-Started-Using-JSON "For example, when you want to add functionality, like JSON support.") class.  Whenever this happens, methods are discovered first in the concrete class, and then the classes it inherits from.

I'll demonstrate this by adding the `ExtendedServer` class:

```C#
namespace SampleServer
{
    class ExtendedServer : ExampleServer
    {
        [RestRoute(Method = HttpMethod.GET, PathInfo = @"^/foo/\d+$")]
	    public void HandleNewFoo(HttpListenerContext context)
	    {
        	this.SendTextResponse(context, "I need a new foo.");
    	}
	}
}
```

Now, if our main method creates an `ExtendedServer` object instead of an `ExampleServer`, traffic that originally would have been routed to `HandleFoo` will be sent instead to `HandleNewFoo`.

You can also [override methods](http://msdn.microsoft.com/en-us/library/ebca9ah3.aspx) from your base class in your concrete class without adding the attributes and that works, too!

```C#
namespace SampleServer
{
    class ExtendedServer : ExampleServer
    {
		// assuming HandleFoo is now marked as virtual in the ExampleServer class
	    public override void HandleFoo(HttpListenerContext context)
	    {
        	this.SendTextResponse(context, "Everybody is kung foo fighting...");
    	}
	}
}
```

## Responding To Routed Requests ##

`RestServer` provides several helper methods to respond to requests. They are completely optional, and you do not have to use them. Prior to calling these methods, you can modify the [`HttpListenerContext.Response`](http://msdn.microsoft.com/en-us/library/vstudio/system.net.httplistenercontext.response) object, setting whatever values you like.  They will not be overridden except where noted.

Because these methods will all call the `Close()` method on the `Response` object, you will not be able to modify the `Response` object afterwards and expect it to do anything.

### 404 - Not Found ###

The `NotFound` method can be used to quickly send a [404 Not Found](http://en.wikipedia.org/wiki/HTTP_404) response.

```C#
this.NotFound(context);
```

This will override the following `Response` properties with the noted values:

- `Content` : &lt;h1&gt;Not Found&lt;/h1&gt;
- `ContentType` : text/html
- `StatusCode` : 404
- `StatusDescription` : Not Found

You can also provide custom 404 errors by providing your own payload and content type.

```C#
this.NotFound(context, "Custom 404 Error", ContentTypes.TXT);
```

In this case, the `NotFound` method will only override the `StatusCode` and `StatusDescription` values of the `Response` object with default values, and the values passed in will be used for `Content` and `ContentType`.

### Respond With Text ###

Use the `SendTextResponse` method to return any kind of response in plain text.  It will set the `ContentEncoding` value to whatever you pass in ([UTF-8](http://en.wikipedia.org/wiki/UTF-8) by default) and encode your text into the response output stream for you.

```C#
this.SendTextResponse(context, "I drank what?");
```

or

```C#
this.SendTextResponse(context, Encoding.ASCII, "I volunteer as tribute!");
```

### Respond With File ###

You can respond with a file using the `SendFileResponse` method and the path to the file to return.

```C#
this.SendFileResponse(context, "path/to/file.png");
```

## Serving Static Files ##

If a matching route is not found for a `GET` request (and **ONLY** for a `GET` request), `RestServer` will try to find a file in the `[[calling-assembly-location]]\webroot` directory using the path info.

For example, if you request `http://localhost:1234/images/popeye.png`, it will try to return the file `[[calling-assembly-location]]\webroot\images\popeye.png`.

If a directory is specified, but no file, it will look for an `index.html` file in the directory specified.

If the file does not exist, then a [404 Not Found](http://en.wikipedia.org/wiki/HTTP_404) response is returned.

### Changing The Web Root Directory ###

You can change what folder is used as the web root directory at any time, even after the server has started.

```C#
// If you specify on the constructor, you must provide host and port first
var server  = new ExampleServer("localhost", "1234", @"c:\new\web\root");

server.Start();

// No exception!  You can totally do this anytime!
server.WebRoot = @"c:\path\to\web\root";
```

## Using the EventLog ##

The easiest way to get information about exceptions is to use an [`EventLog`](http://msdn.microsoft.com/en-us/library/system.diagnostics.eventlog(v=vs.100).aspx).  `RestServer` exposes a public property (`RestServer.EventLog`) that can have an `EventLog` object attached to it.

If an `EventLog` has been provided, any exceptions encountered in the base `RestServer` class will be logged out to the event log.

A protected method (`RestServer.Log`) is also provided to classes that extend `RestServer` to make it easy to log out any kind of message, not just exceptions.

For exceptions, you can pass the [`Exception`](http://msdn.microsoft.com/en-us/library/system.exception(v=vs.100).aspx) object:

```C#
try
{
	// do something dangerous here!
}
catch (Exception e)
{
	this.Log(e)
}
```

And for everything else, a simple string should be sufficient:

```C#
this.Log("All your base are belong to us.");
```
