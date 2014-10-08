This abstract class provides properties and methods to support logging messages to a configurable [`EventLog`](http://msdn.microsoft.com/en-us/library/system.diagnostics.eventlog(v=vs.100).aspx).

>`RestServer`, `RestClient` and `RestRequest` all inherit `AbstractEventLogger`.

## Methods ##

### Log (Exception) ###

Writes exception information to the specified `EventLog` (if it has been provided).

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

### Log (String) ###

Writes message string to the specified `EventLog` (if it has been provided).

```C#
this.Log("All your base are belong to us.");
```

## Properties ##

### EventLog : *EventLog* ###

Get or set an `EventLog` object for writing messages.