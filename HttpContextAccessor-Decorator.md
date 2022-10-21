This decorator allows Attributes to get the HttpContext instance injected into one of its properties by annotating it with the `JeyDotC.JustCs.Configuration.InjectAttribute`.

## Activation

To activate this decorator, you need to register it at your program's startup, either at your Main function or your Startup class:

```csharp
JustCsSettings.AttributeDecorators.Add(
    new DefaultPropsDecorator()
);
```

> **Note for ASP.Net MVC:** This is automatically added by the `app.WithJustCs()` extension method when you follow [[these steps|ASP.Net Full Setup]].

## Usage

Just annotate a property of type `HttpContext` with the `[Inject]` annotation.

```csharp
record MyComponentProps : IElementAttributes {
  [Inject]
  public HttpContext? Context { get; init; }
}

class MyComponent : ComponentElement<MyComponentProps> {

  public Element Render(MyComponentProps props) 
    => _<H1>(
        props.Context.Request.HttpMethod,
        props.Context.Request.Path
      );
}
```

## Important Note

Use this capability as sparingly as possible, since HttpContext is quite a powerful object, and accessing it could risk your views to be doing way more than what's expected from them.

## Related
* [[AntiForgeryToken]]