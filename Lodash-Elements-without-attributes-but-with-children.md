Signatures:

```csharp
Element _<TElement>(params Element[] children)
            where TElement : Element, new()

Element _<TElement>(IEnumerable<Element> children)
    where TElement : Element, new()
```

The above overrides allow to set the element/component's children.

There are two ways to set the children: One is to send each one as a parameter, the other is sending a collection of them.

Examples: 

```csharp
_<Div>(
    _<Div>(),
    _<Div>(),
    _<Div>()
); 

// <div>
//    <div></div>
//    <div></div>
//    <div></div>
// </div>

var listOfDivs = new List<Div>{
    _<Div>(),
    _<Div>(),
    _<Div>(),
};
_<Div>(listOfDivs);

// <div>
//    <div></div>
//    <div></div>
//    <div></div>
// </div>
```

## Related
* [[The Fragment element (aka: spread operator)|Lodash-The-Fragment-element]]: `_(...chidren)`