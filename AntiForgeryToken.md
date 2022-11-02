This is a special component that acts as the [@Html.AntiForgeryToken()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.viewfeatures.htmlhelper.antiforgerytoken?view=aspnetcore-6.0) ASP.Net helper.

## Setup

In order to make this component work, you need to perform the [[ASP.Net Full Setup]], which will enable the necessary decorators and services for it.

## Usage

Usage is similar to the regular ASP.Net:

### At your view

Just invoke the `AntiForgeryToken` component **within a form**.

```csharp
public sealed class EditFooView : ComponentElement<EditFooViewAttributes> {
  public Element Render(EditFooViewAttributes props)
    => _<Form>(new Attrs { Method = "Post", Action = "Foo/Edit" },
      _<AntiForgeryToken>(),
      // ....
    )
}
```

The above will generate a hidden field with the anti-forgery token to be validated by the controller.

It will make full usage of the ASP.Net anti-forgery configuration, so, you can just use the full setup as illustrated in the [Microsoft Docs](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-6.0).

### At your Controller

On your controller, you can annotate the methods with the `[ValidateAntiForgeryToken]` which will validate it prior its execution:

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Edit([FromBody] EditFooViewAttributes props)
{
    // ...

    return RedirectToAction();
}
```

You can see an example of all these features at the [Example.Mvc](https://github.com/JeyDotC/JustCs/tree/develop/Example.Mvc) source code.