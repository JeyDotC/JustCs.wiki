Signatures:

```csharp
Element _<TElement>(IElementAttributes? attributes, params Element[] children)
            where TElement : Element, new()

Element _<TElement>(IElementAttributes? attributes, IEnumerable<Element> children)
    where TElement : Element, new()
```

The above overrides allow to set the element/component's attributes and children.

There are two ways to set the children: One is to send each one as a parameter, the other is by sending a collection of them.

Examples: 

```csharp
_<Div>( new Attrs { Class="row"}, // Attributes as first parameter
    // Children as the other ones.
    _<Div>(new Attrs { Class="col"}),
    _<Div>(new Attrs { Class="col"}),
    _<Div>(new Attrs { Class="col"})
); 

// <div class="row">
//   <div class="col"></div>
//   <div class="col"></div>
//   <div class="col"></div>
// </div>

var listOfDivs = new List<Div>{
    _<Div>(new Attrs { Class="col"}),
    _<Div>(new Attrs { Class="col"}),
    _<Div>(new Attrs { Class="col"}),
};
_<Div>(new Attrs { Class="row"}, // Attributes as the first parameter
  // The list of children as the second.
  listOfDivs
);

// <div class="row">
//   <div class="col"></div>
//   <div class="col"></div>
//   <div class="col"></div>
// </div>
```

## Related
* [[Elements without attributes but with children|Lodash-Elements-without-attributes-but-with-children]]: `_<ElementType>(...chidren)`