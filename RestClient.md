*Grapevine.Client.RESTClient*

Represents a server exposing resources to interact with.

## Constructor ##
A `RESTClient` takes only one parameter: the base URL.  All requests sent will use this as the base of their resource path.

```C#
var client = new RESTClient("localhost:1234");
```

## Methods ##

### Execute (RESTRequest request) : *RESTResponse* ###

Use the `Execute` method to send a `Grapevine.Client.RESTRequest` to remote server the client is referencing and get a `Grapevine.Client.RESTResponse`.

```c#
// sends a GET request to http://localhost:1234/resource/path
RESTResponse response = client.Execute(new RESTRequest("/resource/path"));
```

## Properties ##

### BaseUrl : *String* ###

Get the base URL value passed to the constructor.

### Cookies : *[CookieContainer](http://msdn.microsoft.com/en-us/library/system.net.cookiecontainer(v=vs.110).aspx)* ###

Get and/or otherwise interact with the `CookieContainer` for this client.  All cookies are sent with each request, and the container is updated with cookies from the response.

### Credentials : *[NetworkCredential](http://msdn.microsoft.com/en-us/library/system.net.networkcredential.aspx)* ##

Get or set the credentials to be used when interacting with this client.  If no credentials are provided, none are sent.