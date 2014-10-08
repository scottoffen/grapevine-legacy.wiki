Once you've added `Grapevine` to your project, you can easily interact with RESTful APIs using an instance of the [`RestClient`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestClient.cs) class.

>`RestClient` inherits from [`AbstractEventLogger`](https://github.com/scottoffen/Grapevine/wiki/AbstractEventLogger).

## Constructor ##
A `RestClient` takes only one parameter: the base URL.  All requests sent will use this as the base of their resource path.

```C#
var client = new RestClient("localhost:1234");
```

## Methods ##

### Execute (RestRequest request) : *RestResponse* ###

Use the `Execute` method to send a [`Grapevine.RestRequest`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestRequest.cs) to remote server the client is referencing and get a [`Grapevine.RestResponse`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestResponse.cs).

```C#
// sends a GET request to http://localhost:1234/resource/path
RestResponse response = client.Execute(new RestRequest("/resource/path"));
```

## Properties ##

### BaseUrl : *String* ###

Get the base URL value passed to the constructor.

### Cookies : *[CookieContainer](http://msdn.microsoft.com/en-us/library/system.net.cookiecontainer(v=vs.110).aspx)* ###

Get and/or otherwise interact with the `CookieContainer` for this client.  All cookies are sent with each request, and the container is updated with cookies from the response.

### Credentials : *[NetworkCredential](http://msdn.microsoft.com/en-us/library/system.net.networkcredential.aspx)* ##

Get or set the credentials to be used when interacting with this client.  If no credentials are provided, none are sent.