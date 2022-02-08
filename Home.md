Welcome to JustCs, this is a library to render HTML using just C#. It is thought as an alternative to templating engines like razor.

### But, why?

The idea with this library is to provide an alternative for developers to dynamically render HTML on the server in a way that is relatively easy to learn and master, and, hopefully, easy to read too.

You might want to consider this library if:
* You don't want to deal with another language with, not only its own syntax, but also with its own rules and mechanics on how to load and compose things.
* You want to create reusable components in a really simple way.
* You don't deem the closeness to HTML language as something too important. Yet, we do our best effort to make the code look like HTML.
* You like React and want something alike in the server side. 

## Installation on ASP.NET core 5+

```shell
dotnet add package JeyDotC.JustCs --version 1.0.3
dotnet add package JeyDotC.JustCs.Mvc --version 1.0.0
```

> **Note:** The core assembly can be used to work with any web framework (e.g. Nancy, ASP) because it has no dependencies other than dotnet core 5 or newer. 
> 
> For now there's only the ASP implementation. Depending on how good the library does or if someone requests it, we could make implementations for other frameworks.

## Setup

At your Startup.cs file, add this to your controller options:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers(options =>
    {
        options.WithJustCs(); //<-- This allows API controllers to render JustCs HTML views.
    });
}
```

## Basic Usage

### Create a component

Just create a class that extends `ComponentElement` (or `ComponentElement<>`) and implement the `Render` method.

```csharp
public class MyPage : ComponentElement
{
    protected override Element Render(IElementAttributes props) =>
        _<Html>(
            _<Head>(
                _<Title>("Hello World")
            ),
            _<Body>(
                _<H1>("Hello from JustCs!")
                _<Form>(new Attrs { Method = "POST", Action = "/login" },
                    _<Label>(new Attrs { For = "username" }, "Username"),
                    _<Input>(new Attrs { Id = "username", Name = "username", Type = "text", Placeholder = "User Name" }),

                    _<Label>(new Attrs { For = "password" }, "Password"),
                    _<Input>(new Attrs { Id = "username", Name = "username", Type = "password" }),

                    _<Button>(new Attrs { Type = "submit" }, "Login"),
                )
            )
        );
}
```

### Return the view as a response

At your controller, just create a `View<>` instance which will serve as the HTTP response.

```csharp
[ApiController]
[Route("[controller]")]
public class MyPageController : ControllerBase
{
    [HttpGet]
    public IView Index() => new View<MyPage>();
}
```

The View class, since it serves as the response, which means you can set the status code and headers too.

```csharp
[ApiController]
[Route("[controller]")]
public class MyPageController : ControllerBase
{
    [HttpGet]
    public IView Index() => new View<MyPage>();

    [HttpGet]
    public IView Error() => new View<MyErrorPage>(null, HttpStatusCode.ServerError)
                    .WithHeader("X-Some-Header", "some-value");
}
```
