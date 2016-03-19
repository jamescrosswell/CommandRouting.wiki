# Basic Concepts

The two key concepts in Command Routing are:

1. Commands
2. Command Handlers

## Commands

A Command is just a [POCO](https://en.wikipedia.org/wiki/Plain_Old_CLR_Object).

In ASP.NET MVC you might have an action method that takes two parameters, such as `string username` and `string password`. In Command Routing you would instead have a *Command* object with two properties:

```csharp
public class SignInRequest {
    public string Username { get; set; }
    public string Password { get; set; }    
}
```

## Command Handlers

Command Handlers are classes that implement the `ICommandHandler` interface:

```csharp
public interface ICommandHandler<in TRequest>
{
    HandlerResult Dispatch(TRequest request);
}
```

As you can see, it's a pretty simple interface consisting of a single `Dispatch` method that takes a request model as a parameter and returns a `HandlerResult`.

TODO
