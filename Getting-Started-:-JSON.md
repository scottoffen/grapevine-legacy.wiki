##Requesting and Responding With JSON##

Add these methods and a dependency on [Json.NET](http://james.newtonking.com/json) to make it easy for your `RestServer` to send/recieve JSON.

	protected JObject GetJsonPayload(HttpListenerRequest request)
    {
        JObject json = null;
        string jsonstring = null;

        try
        {
            using (var reader = new StreamReader(request.InputStream, request.ContentEncoding))
            {
                jsonstring = reader.ReadToEnd();
            }
            json = JObject.Parse(jsonstring);
        }
        catch { }

        return json;
    }

    protected void SendJsonResponse(HttpListenerContext context, JObject json)
    {
        var buffer = context.Request.ContentEncoding.GetBytes(json.ToString());
        var length = buffer.Length;

        context.Response.ContentType = ContentType.JSON.ToValue();
        context.Response.ContentEncoding = Encoding.UTF8;
        context.Response.ContentLength64 = length;
        context.Response.OutputStream.Write(buffer, 0, length);
        context.Response.OutputStream.Close();

        context.Response.Close();
    }