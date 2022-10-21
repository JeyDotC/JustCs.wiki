This decorator will try to inject required services into the attribute. 

The services will be taken from the `System.IServiceProvider` instance given in the decorator's constructor, and injected into those properties annotated with the `[Inject]` attribute.

## Activation

To activate this decorator, you need to register it at your program's startup, either at your Main function or your Startup class. 

In this case you need to provide an `IServiceProvider` instance which might vary depending on the framework or DI library used.

```csharp
JustCsSettings.AttributeDecorators.Add(
    new ServiceProviderAttributesDecorator(serviceProvider)
);
```

> **Note for ASP.Net MVC:** This is automatically added by the `app.WithJustCs()` extension method when you follow [[these steps|ASP.Net Full Setup]].

For ASP.Net MVC, you can use the application's provider available at the `Configure` method of your `Startup` class:

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Add services to the DI container as usual...
    }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        // Configure the app as usual...
        JustCsSettings.AttributeDecorators.Add(
          new ServiceProviderAttributesDecorator(app.ApplicationServices)
        );
    }
}
```

If you're using another DI library, and it doesn't provide an `IServiceProvider` instance, you can just implement the [interface](https://learn.microsoft.com/es-es/dotnet/api/system.iserviceprovider?view=net-6.0) which is rather simple.

## Usage

Once your service provider has been configured, all you need to do, is annotate the properties that require a service with `[Inject]`:

```csharp
record MyComponentAttributes : IElementAttributes {
    [Inject]
    public ISomeService? SomeService {get; init; };
}

class MyComponent : ComponentElement<MyComponentAttributes> {
    protected override Element Render(MyComponentAttributes attributes) {
        var someValue = attributes.SomeService.GetSomeValue();

        return _<Div>(
          _<Strong>(someValue.Prop1),
          ": ",
          _<Span>(someValue.Prop2)
        );
    }
     
}
```

## Notes on the decorator's behavior

If the service is not available in the `IServiceProvider`, the injected object will be `null`.

Any previously existing property value will be just replaced by what this decorator resolves.

If user doesn't provide an attributes instance, e.g `_<MyComponent>()`, this decorator will just ignore the component. This can be fixed by registering the [[Default Values]] decorator before registering this one.

**Async Operations Are Not Yet Supported!** This is intentional, in fact, the entire JustCs library is written to not support async operations. The idea is to avoid this library to be misused by giving it the power of performing tasks that should be done by other parts of the system, also, this library will require some thread safety measures to be implemented before considering such feature.

## Related
* [[ASP.Net Full Setup]]