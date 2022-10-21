This is a simple class that inherits from `JeyDotC.JustCs.View`, but also implements `Microsoft.AspNetCore.Mvc.IActionResult` interface, making it useable in places where such interface is expected, typically, a controller method that might result in a redirect or on a view depending on certain conditions.

```csharp
public IActionResult SomeAction()
  => _someCondition ? new MvcView<MyView>() : Redirect("/");
```

Since `MvcView` inherits from `JeyDotC.JustCs.View`, they share the same methods and extensions.

```csharp
public IActionResult SomeAction()
  => new MvcView<MyView>(null, HttpStatusCode.Accepted)
      .WithHeader("Content-Type", "application/json");
```

## Related
* [[HttpContextAccessor Decorator]]