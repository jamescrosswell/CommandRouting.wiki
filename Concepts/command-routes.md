Command Routes can be configured to convert HTTP requests into [Commands](./commands), which then get dispatched to a pipeline of one or more [Command Handlers](./command-handlers).

```csharp
var routeBuilder = new CommandRouteBuilder(app.ApplicationServices);

routeBuilder
    .Get("hello/{name:alpha}")
    .As<SayHelloRequest>()
    .RoutesTo<IgnoreBob, SayHello>();

app.UseRouter(routeBuilder.Build());

```

Using the fluent syntax to create command routes you first specify an HTTP method (`Delete`, `Get`, `Head`, `Options`, `Patch`, `Post` or `Put`) and a route template for your route.

```csharp
    .Get("hello/{name:alpha}")
```

Then you specify the Command that will be received on this route. During [Request Activation](./request-activation) command routing will deserialize the HTTP message and parse any route values in order to construct an instance of this Command object.

```csharp
    .As<SayHelloRequest>()
```

Finally you need to specify the command pipeline that will handle these commands. The command pipeline is simply an ordered list of command handlers that are capable of handling the specified command request type (in this case `SayHelloRequest`).

```csharp
.RoutesTo<IgnoreBob, SayHello>();
```
