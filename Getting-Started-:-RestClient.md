More code, less talk.  This should give you everything you need!

	// Create a new client by passing in a base url
	var client = new RestClient("http://localhost:1234");

	// Proivde the client with network credentials, if needed
	client.Credentials = new NetworkCredential("username", "password");

	// You can interact with the cookies passed to/from this client directly by accessing:
	// client.Cookies

	// Create a new request (lots of overloads for this, check them out)
	var request = new RestRequest();

	// Method defaults to GET
	request.Method = HttpMethod.POST;

	// Content type defaults to ContentType.TXT (text/plain)
	request.ContentType = ContentType.HTML;

	// Add the parameterized resource path and the value for the parameter
    request.Resource = "/foo/{id}";
    request.AddParameter("id", "1234");

	// Add key/value pairs to the url query string
    request.AddQuery("index", "55");
	
	// Set the timeout for the request
	request.Timeout = 500;

	// Give the request a payload
	request.Payload = "This is the request payload";

	// Headers can be manipulated on the request as well
	request.Headers.Add(HttpRequestHeader.CacheControl, "no-store, must-revalidate");

	// Get the response by passing the request to the client
	// This will call .Reset() on the request when completed, which means it will reset 
	// the payload and all parameter and query string values.  Headers will not be changed.
	var response = client.Execute(request);

	// RestResponse gives you a lot of useful information
	Console.WriteLine(response.ResponseUri + " : " + response.StatusCode + " : " + response.ElapsedTime);