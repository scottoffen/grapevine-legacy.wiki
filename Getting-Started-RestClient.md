The classes `RestClient`, `RestRequest` and `RestResponse` work together in such a way that it makes no sense to talk about them independently. So, here is how it works.

##RestClient##

[`RestClient`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestClient.cs) is a class that represents the server that is hosting the resources you want to work with.  Usually, this would just be a protocol, host and optional port.

	var client = new RestClient("http://localhost:1234");

However, if all of your resources are accessed from a common path entry point, then it would make sense to add that to the base url you pass to the constructor as well.


	var client = new RestClient("http://localhost:1234/services");

From there, if you need to provide any access credentials to the client, you can do that by using the `Credentials` property.

	client.Credentials = new NetworkCredential("username", "password");

Likewise, you can interact with the cookies sent to and recieved from this client via the `Cookies` property.

	var cookie = new Cookie("sessionid", "A113");
	client.Cookies.Add(cookie);

And now you have a working client!  From here, all you do is call the `Execute` method and pass it a `RestRequest`, and it will return a `RestResponse`.  Easy peasy, rice and cheesy.

##RestRequest##

A [`RestRequest`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestRequest.cs) represents a resource you want to interact with and a method of interacting with it.  The resource itself is agnostic with respect to the client it is executed on, as you will pass the request to a client for execution.

I really, really hate having to worry about the order in which I pass parameters, especially to a constructor, so I included many, many constructor overloads.  Seriously, a whole big bunch of them.

I won't enumerate them in this guide, but here is a very basic one.  (You could also pass no parameters.)

	var request = new RestRequest("/user/{id}");

Notice that I can put placeholders into the resource by containing them inside curly braces, so it can be used over and over again!  **BUT**, you will need to provide values for the placeholder before it can be executed, and those placeholder values are cleared after the execution. You do that via the `AddParameter` method.

	request.AddParameter("id", "1234");

If you change the resource after adding parameters, you will need to re-add the parameters, as they get cleared in anticipation.

	request.Resource = "/person/{id}";
	request.AddParameter("id", "1234"); // Still need to do this again

You can modify the HTTP Method via the `Method` property.

	request.Method = HttpMethod.GET;

You can change the content type of the payload (if any) to suite your needs. 

	request.ContentType = ContentType.JSON;
	request.Payload = "{\"key\":\"value\"}";

And even add key/value pairs to the query string.

    request.AddQuery("index", "55");

If you want it to wait more than 500 milliseconds for a response, up the timeout value!

	request.Timeout = 5000;

Finally, you can control the headers sent with the request.

	request.Headers.Add(HttpRequestHeader.CacheControl, "no-store, must-revalidate");

And your request is ready to be executed! Release the [Kraken](http://en.wikipedia.org/wiki/Kraken)!

##RestResponse##

You can only get a [`RestResponse`](https://github.com/scottoffen/Grapevine/blob/master/Grapevine/RestResponse.cs) as a return value from the `Execute` method of the `RestClient`.

	var response = client.Execute(request);

This gives you a lot of [useful information](https://github.com/scottoffen/Grapevine/wiki/RestResponse), including the response content.

In addition to providing the response, when the Execute method is called, the client cookies are updated and the [`Reset`](https://github.com/scottoffen/Grapevine/wiki/RestRequest#reset-) method is called on the request.
