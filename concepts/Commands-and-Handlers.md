# Overview 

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

A Command Handler is any class implementing one of the `ICommandHandler` interfaces below:

```csharp
public interface ICommandHandler<in TRequest>
{
    HandlerResult Dispatch(TRequest request);
}

public interface ICommandHandler<in TRequest, out TResponse>: ICommandHandler<TRequest>
{
}
```

As you can see, it's a pretty simple interface consisting of a single `Dispatch` method that takes a request model as a parameter and returns a `HandlerResult`. The easiest way to see how this works is just to see an example handler:

```csharp
public class IgnoreBob : ICommandHandler<SayHelloRequest, string>
{
    public override HandlerResult Dispatch(SayHelloRequest request)
    {
        return request.Name.ToLowerInvariant() == "bob"
            ? new Handled<string>($"I don't want to talk to you { request.Name }")
            : new NotHandled();
    }
}
```

Here we have a handler that can handle any `SayHelloRequest`. If it handles the request then it returns a `Handled<string>` result. If it can't handle the request then it returns a `NotHandled` result.

Most of the time it will be easier to descend from the CommandHandler abstract base class, since this provides a couple of helper methods that will make your code a bit more fluent. Here's an example of the same command handler that descends from the abstract base class rather than implementing the ICommandHandler interface directly:

```csharp
public class IgnoreBob : CommandHandler<SayHelloRequest, string>
{
    public override HandlerResult Dispatch(SayHelloRequest request)
    {
        return request.Name.ToLowerInvariant() == "bob"
            ? Handled($"I don't want to talk to you { request.Name }")
            : Continue();
    }
}
```

It's almost the same, however the base class provides two helper methods: `Handled` and `Continue` (since if the command is not handled it *continues* to the next handler in the pipeline).
