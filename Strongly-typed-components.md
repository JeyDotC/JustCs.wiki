In the previous section we learnt how to pass info to the components through attributes. But the mechanism is inconvenient and dangerous, requiring to unbox and null-check the value.

This weakly typed attributes mechanism is useful for native HTML elements which are quite flexible on the attributes they can have, but not too much for Components.

To avoid these inconveniences, our components can inherit from `ComponentElement<TProps>` instead of `ComponentElement`.

Let´s retake our `HelloWorld` component from the [[previous page|The-structure-of-a-component]].

Instead of doing this:

**HelloWorld.cs (OLD VERSION)**

```csharp
using JeyDotC.JustCs;
using JeyDotC.JustCs.Html;
using JeyDotC.JustCs.Html.Attributes;

namespace MyApp {
    sealed record SomeAttributes : IElementAttributes 
    {
          public string Name { get; init; }
    }

    sealed class HelloWorld : ComponentElement
    {
        protected override Element Render(IElementAttributes props) => 
            _<H1>( 
                new Attrs { Id = "h1-id", Class = "h1-class" },
                "Hello ", (props as SomeAttributes)?.Name
            );
    }
}
```

We can do this:

**HelloWorld.cs**

```csharp
using JeyDotC.JustCs;
using JeyDotC.JustCs.Html;
using JeyDotC.JustCs.Html.Attributes;

namespace MyApp {
    sealed record SomeAttributes : IElementAttributes 
    {
          public string Name { get; init; }
    }

    sealed class HelloWorld : ComponentElement<SomeAttributes>
    {
        protected override Element Render(SomeAttributes props) => 
            _<H1>( 
                new Attrs { Id = "h1-id", Class = "h1-class" },
                "Hello ", props.Name
            );
    }
}
```

As you can see, this time we're declaring a component that only accepts an instance of `SomeAttributes` as attributes.

The parent class will take care of unboxing and null-checking the received attributes, so, you, as components author, can be sure of what the Render method will receive.

> Sadly, the above checks happen at runtime and not at compilation time. This is a (hopefully small) price we have to pay for the (\_) factory method.

Now, in our controller, we can only use our component if we provide the correct attributes type:

**MyController.cs**

This will work:

```csharp
public IView Index() => new View<HelloWorld>(new SomeAttributes{
    Name = "Craig"
});
// GOOD: <h1>Hello Craig</h1>
```

This will throw an `InvalidOperationException` because `Attrs` is not an instance of `SomeAttributes`

```csharp
public IView Index() => new View<HelloWorld>(new Attrs{
    Id = "This Shouldn't work!"
});
// BAD: InvalidOperationException!
```

This will throw an `InvalidOperationException` because we're sending null.

```csharp
public IView Index() => new View<HelloWorld>();
// BAD: InvalidOperationException!
```

Now that we know the very basics of creating a component, let's jump into the fun part, [[composing them|Composing components]]!

## Related
* [[Composing components]]
* [[The low dash (\_) method (aka: element factory)|Lodash]]