A Command is just a _plain old CLR object_ ([POCO](https://en.wikipedia.org/wiki/Plain_Old_CLR_Object)).

In ASP.NET MVC you might have an action method that takes two parameters:

```csharp
public class SignInController
{
    public IActionResult SignIn(string username, string password)
    {
        // blah blah blah
    }
}
```

In Command Routing you would instead have a *Command* object with two properties:

```csharp
public class SignInRequest {
    public string Username { get; set; }
    public string Password { get; set; }    
}
```

One of the advantages of this approach is that it makes it much easier to create generic actions that can be performed on commands... such as [Command Handlers](./command-handlers) ::smiley::.
