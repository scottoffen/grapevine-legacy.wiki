[`RestResponse`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestResponse.cs) is returned from the `Execute()` method of a [`RestClient`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestClient.cs).

## Constructor ##

`RestResponse` does not expose any public constructors.

## Methods ##

`RestResponse` does not expose any public methods.

## Properties ##

All public properties are read only.

### Content : *String* ###

Returns the content of the response.

### ContentEncoding : *String* ###

Returns the method that is used to encode the body of the response.

### ContentLength : *long* ###

Returns the length of the content returned by the request.

### ContentType : *String* ###

Returns the content type of the response.

### Cookies : *[CookieCollection](http://msdn.microsoft.com/en-us/library/system.net.cookiecollection(v=vs.110).aspx)* ###

Returns the cookies that are associated with this response.

### ElapsedTime : *long* ###

Returns the elapsed time of the request in milliseconds.

### Error : *String* ###

Returns the error message if an error occurred in executing the request.

### ErrorStatus : *[WebExceptionStatus](http://msdn.microsoft.com/en-us/library/system.net.webexceptionstatus.aspx)* ###

Returns the `WebExceptionStatus` of the request (`WebExceptionStatus.Success` if there was no error).

### Headers : *[WebHeaderCollection](http://msdn.microsoft.com/en-us/library/system.net.webheadercollection.aspx)* ###

Returns the headers that are associated with this response.

### ResponseStatus : *String* ###

Returns the response status code for this response.

### ResponseUri : *[Uri](http://msdn.microsoft.com/en-us/library/vstudio/system.uri)* ###

Returns the `URI` of the Internet resource that responded to the request.

### ReturnedError : *Boolean* ###

Returns true if the response is an error response.

### Server : *String* ###

Returns the name of the server that sent the response.

### StatusCode : *[HttpStatusCode](http://msdn.microsoft.com/en-us/library/system.net.httpstatuscode.aspx)* ###

Returns the `HttpStatusCode` of the response.

### StatusDescription : *String* ###

Returns the status description returned with the response.