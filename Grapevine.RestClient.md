Once you've added `Grapevine` to your project, you can easily interact with RESTful APIs using an instance of the `RestClient` class.

##Constructor##
A RestClient takes only one parameter: The base url.  All requests sent will use as the base of their resource path.

	var client = new RestClient("localhost:1234");

##Methods##

###Execute (RestRequest request) : *RestResponse*###
Use the `Execute` method to send a `RestRequest` to the client and get a `RestResponse`.

	RestRequest request = new RestRequest("/service/path");
	RestResponse response = client.Execute(request);

##Properties##

###BaseUrl : *String*###

Get the base url value passed to the constructor.

###Cookies : *CookieContainer*###

Get and/or otherwise interact with the CookieContainer for this client.  All cookies are sent with each request, and the container us updated with cookies from the response.

###Credentials : *NetworkCredentials*##

Get or set the credentials to be used when interacting with this client.  If no credentials are provided, non are sent.