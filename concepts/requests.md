A request message in Command Routing is just a _plain old CLR object_ ([POCO](https://en.wikipedia.org/wiki/Plain_Old_CLR_Object)).

Probably the easiest way to understand this if you're not familiar with CQRS is by analogy to MVC Action methods. So in ASP.NET MVC you might have an action method that takes two parameters:

```csharp
public class SignInController
{
    public IActionResult SignIn(string username, string password)
    {
        // blah blah blah
    }
}
```

In Command Routing you would instead have a *Request* class with two properties:

```csharp
public class SignInRequest {
    public string Username { get; set; }
    public string Password { get; set; }    
}
```

One of the advantages of this approach is that it makes it much easier to create generic actions that can be performed on requests... such as [Request Handlers](./request-handlers) ::smiley::.
