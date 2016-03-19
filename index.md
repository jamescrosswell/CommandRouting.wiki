# Command Routing

Command Routing can be used to route HTTP requests pipelines of command handlers. By contrast, the standard MVC 6 routing mechanism routes requests to action methods that you defined on MVC Controller classes.

## How does it look?

Here's an example from the Sample project:

```csharp
RouteBuilder routeBuilder = new RouteBuilder {ServiceProvider = app.ApplicationServices};

CommandRouteBuilder commandRoutes = new CommandRouteBuilder(routeBuilder);
commandRoutes
    .Route("hello/{name:alpha}")
    .As<SayHelloRequest>()
    .To<IgnoreBob, SayHello>();

app.UseRouter(routeBuilder.Build());
```

That code snippet configures a route that maps all requests matching `"hello/{name:alpha}"` to a route handler which will create an instance  `SayHelloRequest` from the HTTP request and then dispatch that *Command/Request* to a  *Command Pipeline* consisting of two *Command Handlers* (`IgnoreBob`, `SayHello`).

That's quite a mouthful... so take a look at the [Getting Started](./Getting-Started)  documentation if you want to learn more about *Commands*, *Requests* and *Command Handlers*.

## But why?

Using MVC and WebApi, requests get mapped to action methods on controller classes. Those controllers can have multiple action methods (indeed they usually do) and those methods can accept an arbitrary number of parameters. There are a few things I don't like about this. The main one however is that it violates the Interface Segregation Principle.

### Interface Segregation

For example, consider the following controller:

```csharp
public class SignInController : ApiController
{
    private readonly IAuthenticator _authenticator;
    private readonly IUserSession _userSession;

    public SignInController(IAuthenticator authenticator, IUserSession userSession)
    {
        _authenticator = authenticator;
        _userSession = userSession;
    }

    // POST api/signin
    public void Post([FromBody]SignInRequest signInRequest)
    {
        IUser user;
        bool authenticated = _authenticator.Authenticate(signInRequest, out user);
        if (authenticated)
            _userSession.SignIn(user);
    }

    // DELETE api/signin
    public void Delete()
    {
        _userSession.SignOut();
    }
}
```

Now consider how you would test the `Delete` method on this controller, which signs the user out. In order to test this method we need to create a `SignInController` that has two dependencies, which we provide explicitly via constructor injection:

1. `IAuthenticator`
2. `IUserSession`

But wait a moment... the `Delete` action method doesn't use `IAuthenticator`! Why should we need to supply an `IAuthenticator` in order to test the sign out functionality?

This is clearly a violation of the [Interface Segregation Principle](https://en.wikipedia.org/wiki/Interface_segregation_principle)... and that's just with two methods - it gets worse as you add more action methods to your controllers :disappointed:.

Using Command Routing, each route has it's own separate command pipeline and so you only need to provide the dependencies that are absolutely necessary to execute the specific command or request that you're dealing with - commands don't come with extra baggage.

