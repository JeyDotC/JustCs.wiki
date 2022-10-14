Signature:

```csharp
Element _<TElement>(IElementAttributes? attributes, params Element[] children)
      where TElement : Element, new()
```

With this override you can create elements/components without children but with attributes, all you need to do is send any object that implements `IElementAttributes` interface.

Examples: 

```csharp
_<Div>(new Attrs { Class="container" }); // <div class="container"></div>

_<Img>(new Attrs { Src="somewhere.png" }); // <img src="somewhere.png" />
```

## Related
* [[Element with attributes and children|Lodash-Element-with-attributes-and-children]]: `_<ElementType>(props, ...chidren)`
