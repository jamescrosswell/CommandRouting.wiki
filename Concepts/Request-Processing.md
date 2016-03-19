## Request Processing

In a Command Routing application you'll have *Command Routes* that map a route template to a *Command Pipeline*.

For example you might configure the following route:
```csharp
commandRoutes
    .Get("hello/{name:alpha}")
    .As<SayHelloRequest>()
    .RoutesTo<IgnoreBob, SayHello>();
```

![command routing request process](./command-route-handling.png)

Such requests will be processed by Command Routing as follows:

1. [Activate a request model](./Request-Activation)
2. [Dispatch the request](./Command-Pipeline)
