Signature:

```csharp
Element _<TElement>()
  where TElement : Element, new()
```

This is the simplest of overrides, it allows you to create an element/component without providing any attributes or children.

Examples: 

```csharp
_<Div>(); // <div></div>

_<Img>(); // <img />
```

## Warning

This override cannot be used on strongly typed Components! (Those that extend from `ComponentElement<>`). This is because strongly typed components always expect the correct instance of the attributes type to be provided.

So, this is perfectly possible:

```csharp
class MyVerySimpleComponent : ComponentElement {
    protected override Element Render(IElementAttributes props) => _<Div>();
}

_<MyVerySimpleComponent>(); // <div></div>
```

But this is **not**:

```csharp
class MyStronglyTypedComponent : ComponentElement<MyComponentProps> {
    protected override Element Render(MyComponentProps props) => _<Div>();
}

_<MyStronglyTypedComponent>(); // InvalidOperationException!
```

The above example will compile, but at the moment of rendering, an `InvalidOperationException` will be thrown because we're not providing an adequate `MyComponentProps` instance.

## Related
* [[Element with attributes|Lodash-Element-with-attributes]]: `_<ElementType>(props)`