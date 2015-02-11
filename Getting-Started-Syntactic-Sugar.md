## Elegating the Shiz ##

Experience in creating [REST frameworks in other languages](https://github.com/scottoffen/Metaphor) led me to desire some levels of syntactical elegance that aren't afforded by default in the C# language.  No problem, I'll elegate the shiz out of C# on my own!

## Extension Methods ###

As early as Visual Studio 2008, C# has provided a special kind of static method called [extension methods](http://msdn.microsoft.com/en-us/library/bb383977.aspx), which can be used to extend a class or interface, *but not override it*.

This provides the ability to "add" methods to existing types without creating a new derived type, recompiling, or otherwise modifying the original type.

So, I added some sticky-sweet [syntactic sugar](http://en.wikipedia.org/wiki/Syntactic_sugar) to the `String` type, and **you get to take advantage of that** whenever you use `Grapevine` and reference it in your class.

### String.Capitalize : _String_ ###

Returns the string with the first letter capitalized, and the rest of the letters lower-cased.  Pretty self explanatory, right?

```C#
Console.WriteLine("ignore The MAN BeHinD tHe Curtain.".Capitalize());
> Ignore the man behind the curtain.
```

### String.Matches : _Boolean_ ###

Takes as it's first parameter a [regular expression string pattern](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx), and returns a Boolean value indicating whether the string matches it.  An optional second parameter indicates whether or not you want the match to ignore case, with true being the default value.

```C#
Console.WriteLine("/foo/8675309".Matches(@"^/foo/\d+$"));
> true
```

### String.GrabFirst : _String_ ###

Takes as it's first parameter a [regular expression string pattern](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx), and returns the [first matched group](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx#grouping_constructs) (or null if there aren't any).  An optional second parameter indicates whether or not you want the match to ignore case, with true being the default value.

```C#
Console.WriteLine("/foo/8675309".GrabFirst(@"^/foo/(\d+)$"));
> 8675309
```

### String.GrabAll : [_GroupCollection_](http://msdn.microsoft.com/en-us/library/vstudio/system.text.regularexpressions.groupcollection(v=vs.100)) ###

Takes as it's first parameter a [regular expression string pattern](http://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx), and returns the entire `GroupCollection` for the match.  An optional second parameter indicates whether or not you want the match to ignore case, with true being the default value.

```C#
var all = "/foo/8675309".GrabAll(@"^/(\D+)/(\d+)$");
Console.WriteLine(all[2]);
Console.WriteLine(all[1]);
> 8675309
> foo
```

## These Go To Eleven ##

If I ever start my own rock band someday, I call dibs on using the name "Syntactic Sugar".

<a href="http://xkcd.com/670/"><img src="http://imgs.xkcd.com/comics/spinal_tap_amps.png"></a>

Also, if you'd like to use these extension methods without using `Grapevine`, feel free to consult [this handy gist](https://gist.github.com/scottoffen/9c62a39a2b1787af17e6).