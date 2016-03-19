# Command Routing

Command Routing can be used to route HTTP requests to pipelines of command handlers. By contrast, the standard MVC 6 routing mechanism routes requests to action methods that you defined on MVC Controller classes.

## How does it look?

Here's an example from the Sample project:

```csharp
RouteBuilder routeBuilder = new RouteBuilder {ServiceProvider = app.ApplicationServices};

CommandRouteBuilder commandRoutes = new CommandRouteBuilder(routeBuilder);
commandRoutes
    .Get("hello/{name:alpha}")
    .As<SayHelloRequest>()
    .RoutesTo<IgnoreBob, SayHello>();

app.UseRouter(routeBuilder.Build());
```

That code snippet configures a route that maps all requests matching `"hello/{name:alpha}"` to a route handler which will create an instance of `SayHelloRequest` from the HTTP request and then dispatch that *Request* to a  *Command Pipeline* consisting of two *Command Handlers*: `IgnoreBob` and `SayHello`.
