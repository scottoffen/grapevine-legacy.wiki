This abstract class provides a public `EventLog` property and two protected `Log()` methods to make it easy to log messages to an [`EventLog`](http://msdn.microsoft.com/en-us/library/system.diagnostics.eventlog(v=vs.100).aspx).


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
