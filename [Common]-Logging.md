WCL uses [Microsoft.Extensions.Logging (MEL)](https://github.com/aspnet/Logging) as logging infrastructure. However, you can use logging adapters to enable logging with other logging libraries.

## Library references
* [`WikiClientLibrary.IWikiClientLoggable` interface](https://cxuesong.github.io/WikiClientLibrary/html/e67aa0af-c49b-d2c9-82fb-2edf53fe4055.htm)
* [`WikiClientLibrary.Infrastructures.Logging` namespace](https://cxuesong.github.io/WikiClientLibrary/html/b1ed5ced-530c-41e7-5e39-4a14c83f919c.htm)

## Setup loggers
All the types that implements `IWikiClientLoggable` interface can be associated with an `ILogger` instance via `Logger` property. To enable logging, simply assign it with your logger.
```c#
ILoggerFactory loggerFactory = ...;    // Set up your LoggerFactory here.
var client = new WikiClient { Logger = loggerFactory.CreateLogger("WikiClient") };
var site = new WikiSite("https://en.wikipedia.org/w/api.php") { Logger = loggerFactory.CreateLogger("enwp") };
```

## Scopes
Note that this library uses MEL logging scope to provide extra contextual information, such as the site and the page where the operation is performed. If you need such information, please be careful to use `ILogger` implementations that support scope (i.e. has properly implemented `ILogger.BeginScope<T>(T)` method). For example, you might want to set `includeScopes` parameter to `true` when constructing `ConsoleLogger`, or using `loggerFactory.AddConsole`.

If you are implementing your own scope-enabled `ILogger` types, please take a look at the source code of `BeginScope` in [MS's `ConsoleLogger`](https://github.com/aspnet/Logging/blob/dev/src/Microsoft.Extensions.Logging.Console/ConsoleLogger.cs), or [WCL's 
`TestOutputLogger`](https://github.com/CXuesong/WikiClientLibrary/blob/master/UnitTestProject1/TestOutputLogger.cs).
