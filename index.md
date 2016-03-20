# Command Routing

Command Routing can be used to route HTTP requests to pipelines of command handlers. By contrast, the standard MVC 6 routing mechanism routes requests to action methods that you defined on MVC Controller classes.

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

So what's going on in that example?

## 1. The Route

Firstly, we create a plain old MVC 6 route builder. Then we pass the same into our `CommandRouteBuilder`

```csharp
RouteBuilder routeBuilder = new RouteBuilder {ServiceProvider = app.ApplicationServices};
CommandRouteBuilder commandRoutes = new CommandRouteBuilder(routeBuilder);

```

Then we create a route that will listen for HTTP GET requests on any route matching the template `"hello/{name:alpha}"`.

```csharp
    .Get("hello/{name:alpha}")
```

This example uses GET, but all the other HTTP verbs are also supported of course.

## 2. The Command

The next line tells Command Routing to interpret all incoming requests as a `SayHelloRequest` command:

```csharp
    .As<SayHelloRequest>()
```

`SayHelloRequest` can be any [POCO](https://en.wikipedia.org/wiki/Plain_Old_CLR_Object) with a parameterless constructor. Command Routing will [instantiate the  command](./Request-Activation) automatically from the HTTP Request.

## 3. The Command Pipeline

Finally, the last line tells Command Routing to send all commands that it receives on the route to a *Command Pipeline*.

```csharp
    .RoutesTo<IgnoreBob, SayHello>();
```

A command pipeline is an ordered series of *Command Handlers* capable of handling the same *Request* type. In this case our pipeline consists of two command handlers: `IgnoreBob` and `SayHello`, both of which can handle `SayHelloRequest` commands.

When handling the route, Command Routing passes the command request to each of the handlers in the pipeline until one of them indicates that it has handled the command. At that point, Command Routing exits the pipeline and prepares an appropriate HTTP Response.
