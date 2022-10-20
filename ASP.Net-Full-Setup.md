In order to have all the advantages offered by the [[ASP.Net MVC Integration]], you need to add these invocations to your `Setup` class:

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
        // to enable the HttpContextAccessor decorator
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