# Why Command Routing?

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

Now consider how you would test the `Delete` method on this controller, which signs the user out. In order to test this method we first need to create a `SignInController` with two dependencies:

1. `IAuthenticator`
2. `IUserSession`

This is weird. The `Delete` method doesn't actually use `IAuthenticator` however we have to supply this because the `Post` method does need it. This is clearly a violation of the [Interface Segregation Principle](https://en.wikipedia.org/wiki/Interface_segregation_principle).

It would be possible to work around this by specifying the dependencies as properties rather than constructor arguments, but then our dependencies are no longer explicit - you have to actually look at the code to know which methods require what and therefore what dependencies you need to supply in order to call any particular method... so goodbye code encapsulation.

Using Command Routing however, each route has it's own separate command pipeline and so you only need to provide the dependencies that are absolutely necessary to execute the specific command or request that you're dealing with - commands don't come with extra baggage.
