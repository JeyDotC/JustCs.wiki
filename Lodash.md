The lodash (\_) method is the preferred way to build your component's HTML tree. 

The general structure is as follows:

```csharp
Element _<TElement>(IElementAttributes props, params Element[] children)
  where TElement : Element, new()
```

All other [[overrides|Lodash#_Overrides]] are versions to deal with special cases such as creating elements without attributes, or without children, or providing the children in an IEnumerable, etc.

Nothing keeps you from just instantiating elements, but the (\_) method makes the code shorter and HTML-ish. It is basically a matter of taste to choose one way or the other. 

> **Pro tip:** No matter what way you choose, avoid mixing them! Not because any error could arise, mixing is totally possible, but because inconsistency makes code harder to read, **be consistent with the mechanism you choose**.

Let's, for example, re-implement the Card example from the [[previous section|Composing-components]] with instantiation:

This is possible:

**Card.cs (Instantiating elements)**

```csharp
//...
record CardProps : IElementAttributes {
    public string Title { get; init; }
    public string PictureUrl { get; init; }
}

public sealed class Card : ComponentElement<CardProps> {

    protected override Element Render(CardProps props) => 
        new Div{
            Attributes = new Attrs { Class = "card" },

            Children = new Element[] {
                new Div{ 
                    Attributes = new Attrs { Class = "card-header" },
                    Children = new Element[] {
                        props.Title
                    }
                },

                new Div{
                    Attributes = new Attrs { Class = "card-body" },
                    Children = new Element[]{
                      new Img {
                          Attributes = new Attrs { Src = props.PictureUrl, Class = "card-picture" }
                      },
                      // Here we just render the children.
                      new Div {
                          Attributes = new Attrs { Class = "card-content" },
                          Children = Children
                      }
                    }
                }
            }
        };
}
```

As you can see, the above way is more verbose and can become a headache with large and deep trees.

Then, let's compare that with its way shorter version:

**Card.cs (Using (\_) method)**

```csharp
//...
record CardProps : IElementAttributes {
    public string Title { get; init; }
    public string PictureUrl { get; init; }
}

public sealed class Card : ComponentElement<CardProps> {

    protected override Element Render(CardProps props) => 
        _<Div>(new Attrs { Class = "card" },
            _<Div>(new Attrs { Class = "card-header" }, props.Title),

            _<Div>(new Attrs { Class = "card-body" },
                _<Img>(new Attrs { Src = props.PictureUrl, Class = "card-picture" }),
                // Here we just render the children.
                _<Div>(new Attrs { Class = "card-content" }, Children)
            )
        );
}
```

> **Important Note:** Elements here have no constructors other than default, parameterless constructor. 
>
> This is intentional, the idea here is to keep the Element creation as simple and consistent as possible. 
>
> You could create constructors for your elements/components, of course, but that would be only useful if you decide to use instantiation instead of (\_).
>
> The parameterless constructor is mandatory if you want your component to be usable through (\_) method.

There are some overrides to cover certain scenarios, here's a list of them:

## (\_) Overrides

* `_<ElementType>()`: [[Empty element|Lodash-Empty-element]]: Creates an empty element/component, without attributes or children.
* `_<ElementType>(props)`: [[Element with attributes|Lodash-Element-with-attributes]]: Creates an element/component with attributes, but without children.
* `_<ElementType>(props, ...chidren)`: [[Element with attributes and children|Lodash-Element-with-attributes-and-children]]: The general form, creates an element/component with attributes AND children.
* `_<ElementType>(...chidren)`: [[Elements without attributes but with children|Lodash-Elements-without-attributes-but-with-children]]: Creates an element/component without attributes, but with children.
* `_(...chidren)`: [[The Fragment element (aka: spread operator)|Lodash-The-Fragment-element]]: Creates a `Fragment`, an especial type of element of which only the children are rendered.

## Related
* [[Conditional rendering with (boolean, Element) tuples.|Conditional-rendering-with-tuples]]