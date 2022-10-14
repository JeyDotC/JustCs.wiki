You might have noticed throughout many pages in this wiki that we often create elements like this:

```csharp
_<H1>("Some cool text");

_<P>(new Attrs{ Class = "text-muted"}, "A text muted paragraph");
```

As you can see, we're sending a string as a child for the element we're creating. And no, there's no such thing as a ~~"`_<TextElement>(params string[] children)`"~~. What happens here is that we convert the string values into `TextElement` instances with **implicit conversion**.

## The `TextElement`

As you might have guessed, the `TextElement` is yet another special element, just like [[Fragment|Lodash-The-Fragment-element]], this one is treated differently by the rendering system.

In this case, the regular parts of the Element (the Tag, Attributes and Children) are totally ignored, instead, it has an attribute named `Data` which is nothing but a string.

> **Note:** At the moment of initializing the `Data` property, all occurrences of `<` and `>` are replaced with `&lt;` and `&gt;` respectively.

When rendering, all the system does is take the `Data` property of the `TextElement` class and add it to the HTML as-is. Everything else is just ignored.

So, we could say that all those examples where an string is sent as child of an element, what happens internally is this:

```csharp
_<H1>(
  new TextElement
  {
    Data = "Some cool text",
  }
);

_<P>(new Attrs{ Class = "text-muted"},
  new TextElement 
  {
    Data = "A text muted paragraph"
  }
);
```

## The Implicit Conversions

Since all the string that are sent as children of elements are implicitly converted into `TextElement` instances, you can make any combinations of Elements and string in places where Element instances are expected.

Examples:

**Strings and Elements via params**
```csharp
_<Div>(
  "This a string, followed by",
  _<Span>(" a span element"),
  " and yet another string"
);
```

**Strings and Elements via IEnumerable**
```csharp
var children = new List<Element> {
    "This a string, followed by",
    _<Span>(" a span element"),
    " and yet another string"
};

_<Div>(children);
```

Both of the above examples should produce something similar to this:

```html
<div>This a string, followed by<span> a span element</span> and yet another string</div>
```

### But wait, there's more!

The implicit conversions not only apply to strings, but also to most primitive types like **int**, **float**, **double**, etc.

Below there's a list of types that will get implicitly converted into `TextElement` when sent to a place where an `Element` instance is expected:

* **string**
* **bool**
* **byte**
* **sbyte**
* **short**
* **ushort**
* **int**
* **uint**
* **long**
* **ulong**
* **IntPtr**
* **UIntPtr**
* **char**
* **double**
* **float**

### Important Note:

Except for **string**, all the above values are converted into strings by calling `FormattableString.Invariant`. The strings produced that way might not meet your formatting needs, so, you'll probably prefer to convert your values before sending them as parameters instead of relying on the implicit conversion.

This is also the reason why there's no implementation for some other types like `DateTime`.

> **Secret sauce:** The [[conditional rendering|Conditional-rendering-with-tuples]] via tuples of (boolean, Element) works through implicit conversion too. :shushing_face: 

## Related
* [[Element Attributes]]