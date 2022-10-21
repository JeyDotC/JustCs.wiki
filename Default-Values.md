This decorator will fill a component's missing attribute values with the ones provided by a `DefaultAttributes` static property of that component (if such property exists).

## Activation

To activate this decorator, you need to register it at your program's startup, either at your Main function or your Startup class:

```csharp
JustCsSettings.AttributeDecorators.Add(
    new DefaultPropsDecorator()
);
```

> **Note for ASP.Net MVC:** This is automatically added by the `app.WithJustCs()` extension method when you follow [[these steps|ASP.Net Full Setup]].

## Usage

When defining your component, create a `DefaultAttributes` static property returning the default value of the component's attributes:

```csharp
record MyComponentAttributes : IElementAttributes {
    public string? FirstName {get; init; };
    public string? LastName {get; init; };
}

class MyComponent : ComponentElement<MyComponentAttributes> {
    public static MyComponentAttributes DefaultAttributes => new MyComponentAttributes{
        FirstName = "John",
        LastName = "Doe",
    };

    protected override Element Render(MyComponentAttributes attributes)
        => _<Div>(
            attributes.FirstName,
            " ",
            attributes.LastName
        );
     
}
```

When invoking the component, the defaults will be applied where needed:

```csharp
// Send no attributes
_<MyComponent>(); // <div>John Doe</div>

// Send empty attributes
_<MyComponent>(new MyComponentAttributes()); // <div>John Doe</div>

// Send incomplete attributes
_<MyComponent>(new MyComponentAttributes{ LastName = "Gonzalez" }); // <div>John Gonzalez</div>

// Send full attributes
_<MyComponent>(new MyComponentAttributes{ 
    FirstName = "Veronica",
    LastName = "Gonzalez"
}); // <div>Veronica Gonzalez</div>
```

Notice that, when user provides a partially filled attributes object, the decorator attempts to merge the default values with the provided one, where provided values (if not null) take precedence.

## Notes on the decorator's behavior

Components that don't define a `DefaultAttributes` public static property are ignored.

The decorator will attempt to make a shallow copy of the `DefaultAttributes`, in order to do that, it MUST have a default constructor, otherwise, an exception will be thrown.

The attributes provided during rendering (if any) will be mutated during the process! e.g.

```csharp
var attrs = new MyComponentAttributes{};

// Send full attributes
_<MyComponent>(attrs); // <div>John Doe</div>

// attrs has been mutated!
Console.WriteLine($"{attrs.FirstName} {attrs.FirstName}"); // John Doe
```

## Related

* [[Service Provider (DI)|Service Provider]]