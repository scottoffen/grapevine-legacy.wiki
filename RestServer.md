Once you've added `Grapevine` to your project, creating a REST server is as easy as creating a class that extends [`RestServer`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestServer.cs) and adding methods to it for your routes.

>`RestServer` inherits from [`AbstractEventLogger`](https://github.com/scottoffen/Grapevine/wiki/AbstractEventLogger).

## Constructors ##

There are a number of constructors to choose from, including a no-parameter constructor.  The four parameters that can be sent to the constructor and their defaults are:

- `String` host : Same as the `Host` public property, defaults to *localhost*
- `String` port : Same as the `Port` public property, defaults to *1234*
- `String` webroot : Same as the `WebRoot` public property, defaults to `[calling-assembly-location]\webroot`
- `int` maxThreads : Same as the `MaxThreads` public property, defaults to *5*

## Methods ##

### Start ###

Starts the [`HttpListener`](http://msdn.microsoft.com/en-us/library/vstudio/system.net.httplistener) listening and spins up worker threads to handle incoming requests.

The server will continue to run until either the `Stop` method is called or another thread sets `IsListening` to false (i.e., in a [`RestRoute`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestRoute.cs)).

### Stop ###

Stops the [`HttpListener`](http://msdn.microsoft.com/en-us/library/vstudio/system.net.httplistener) and all worker threads.  This should only ever be called by the main thread.  It will be called automatically if another thread sets `IsListening` to false.

### Dispose ###

`RestServer` implements the [`IDisposable`](http://msdn.microsoft.com/en-us/library/system.idisposable.aspx) interface.  Calls to `Dispose` do the same as calls to `Stop`.

## Properties ##

### BaseUrl : *String* ###

Returns the URL that the server is listening on in the format of `http://[host]:[port]`.

### IsListening : *Boolean* ###

Gets or sets the value `IsListening`.

### Host : *String* ###

Gets or sets the host prefix for the `HttpListener`. Cannot be changed while the server is running.  Attempts to do so will throw a `ServerStateException`.

### MaxThreads : *Int* ###

Gets or sets the number of threads to spin up to handle incoming requests. Cannot be changed while the server is running.  Attempts to do so will throw a `ServerStateException`.

### Port : *String* ###

Gets or sets the port number for the `HttpListener` to listen on.  Cannot be changed while the server is running.  Attempts to do so will throw a `ServerStateException`.

### WebRoot : *String* ###

Gets or sets the location to look for files to be served up by the server.  While this can be changed at any time, the value will only change if the directory exists or if the assembly is able to create the directory.  No error is thrown on failure to change this value.