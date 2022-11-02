The [JeyDotC.JustCs.Mvc](https://www.nuget.org/packages/JeyDotC.JustCs.Mvc) package has some ASP.MVC specific additions to JustCs which makes using it within the framework way easier:

* [[Setup Method Extensions|ASP.Net Full Setup]]: These allow to integrate JustCs with ASP.Net MVC and adds a few [[Attribute Decorators]].
* **A extended version of Service Provider Decorator**: This one has a [[fallback resolver|Service Provider#Adding-fallback-resolvers]] that allows to inject the `HttpContext` object into an attribute's property.
* [[The AntiForgeryToken Component|AntiForgeryToken]]: This is a component that displays an anti-forgery token hidden input, just as the `@Html.AntiForgeryToken()` helper would do.
* [[The MvcView class|MvcView]]: Which allows to return your views as IActionResult instances.

In order to have all the above advantages, you need to add these invocations to your `Setup` class:

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Configure MVC so controllers can return
        // instances of View or MvcView.
        services.AddControllers(options =>
        {
            options.WithJustCs();
        });

        // Add your services to the DI container...

        // Call these two extension methods
        // to allow accessing the HttpContext object
        // and the AntiForgeryToken component.
        services.AddControllersWithViews();
        services.AddHttpContextAccessor();
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        // Configure your app as usual...
        
        // Call this to add the necessary decorators.
        app.UseJustCs();
    }
}
```

Let's explain each addition and its effects:

```csharp
services.AddControllers(options =>
{
    options.WithJustCs();
});
```

The above adds a controller filter to allow your controllers return a `JeyDotC.JustCs.IView` instance. The filter will render the view into an HTML string and add it to the response.

```csharp
services.AddControllersWithViews();
```

The above line configures the necessary services for ASP's anti-forgery system by adding the `Microsoft.AspNetCore.Antiforgery.IAntiforgery` implementation into the dependency injection system. This is necessary for the [[AntiForgeryToken]] component to work.

```csharp
services.AddHttpContextAccessor();
```

The above line provides a means to access the `HttpContext` instance from other places than the controllers, this is needed by the extended Service Provider decorator and the [[AntiForgeryToken]] component to work.

```csharp
app.UseJustCs();
```

The above line will register all the attributes decorators available:

* [[Default Values]]
* [[Extended Service Provider (DI)|Service Provider]] with access to the HttpContext.

## Related
* [[MvcView]]
* [[AntiForgeryToken]]