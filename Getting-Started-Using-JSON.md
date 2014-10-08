[JSON](http://www.json.org/) is a [fantastic](http://marvel.com/comics/characters/1009299/fantastic_four) data exchange format, and working with it can be super easy with [Json.NET](http://james.newtonking.com/json).

While it is outside the scope of this document to give you the complete run down on either of those two technologies, here is a great way to extend all your `RestServer` implementation to handle those lovely [`JObjects`](http://james.newtonking.com/json/help/index.html?topic=html/T_Newtonsoft_Json_Linq_JObject.htm) seamlessly.

## Extending RestServer ##

Start by creating a new abstract class that extends `RestServer`.

```C#
abstract class JsonServer : RestServer
{
}
```

## Getting JSON From The Request ##

To your new `JsonServer` class, add this splendid method to get the JSON payload for you.

```C#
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
    catch Exception (e)
	{
		this.Log(e)
	}

    return json;
}
```

And your routes now have easy access to a `JObject` with a single, simple method call:

```C#
var json = GetJsonPayload(context.Request);
```

## Responding With JSON ##

Because you should never respond with anger - kids and animals can sense that, you know - add this method to make it easy to return your `JObject` as a response. 

```C#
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
```

Which makes it easy to do this:

```C#
this.SendJsonResponse(context, json);
```

## Put It All Together ##

Hold still and listen.  Here is the complete abstract class:

```C#
abstract class JsonServer : RestServer
{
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
}
```

And now just create all your `RestServer` implementations by extending `JsonServer` instead!


***

### Why didn't you do this in the first place? ###

A reasonable question, and one I expected I would be asked at some point in time, so I might as well answer it now.

Earlier versions of Grapevine *could* do this, but it required an additional dependency on Json.NET.  As I figured not everyone would want to use JSON to transport data - and of those, not everyone would want to use Json.NET - it seemed unnecessary to require everyone to download it.

So, ultimately, I didn't do it in the first place so as to allow you the [freedom](http://www.youtube.com/watch?v=lLCEUpIg8rE) you deserve!