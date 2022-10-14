Signatures:

```csharp
Element _(params Element[] children);

Element _(IEnumerable<Element> children);
```

The above overrides can only create one type of element: `Fragment`.

The `Fragment` element is an especial component that allows to display its children without their parent, this component is similar to the React's Fragment element.

You can think of it as an spread operator of sorts. Let's see some examples to clarify it's usage.

Examples: 

```csharp
_<Ul>(
    _<Li>("Some Title", _<Hr>()),
    _(
      _<Li>("Item 1"),
      _<Li>("Item 2"),
      _<Li>("Item 3")
    ),
    _<Li>(_<Hr>())
); 

// The above is equivalent to this:
_<Ul>(
    _<Li>("Some Title", _<Hr>()),
    _<Fragment>(
      _<Li>("Item 1"),
      _<Li>("Item 2"),
      _<Li>("Item 3")
    ),
    _<Li>(_<Hr>())
); 
```

Both of the above examples would produce this:

```html
<ul>
  <li>
    Some Title 
    <hr />
  </li>

  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>

  <li>
    <hr />
  </li>
</ul>
```

Notice that the three `li` elements are not children of `Fragment`, but directly of `ul`.

The above example doesn't seem too useful, but the true magic happens when you use the `Fragment` element in the next two scenarios:

* As "spread operator"
* To return multiple elements at once

## Usage as spread operator

In javascript (and other languages) there's something called _spread operator_, it basically allows to take an array or object and merge it into another in a place of your choice. For example:

```javascript
const someArray = [3, 4, 5];
const result = [1, 2, ...someArray, 6, 7];

console.log(result); // [1, 2, 3, 4, 5, 6, 7]
```

For JustCs, we can use the `Fragment` element to achieve something similar when providing children:

```csharp
var someLiElements = new List<Li>{
    _<Li>(3),
    _<Li>(4),
    _<Li>(5),
};

_<Ul>(
    _<Li>(1),
    _(someLiElements),
    _<Li>(6),
    _<Li>(7)
); 
```

The above example would produce:

```html
<ul>
  <li>1</li>
  <li>2</li>
  <li>3</li>
  <li>4</li>
  <li>5</li>
  <li>6</li>
  <li>7</li>
</ul>
```

This is quite useful when we want to directly insert a list of elements in the middle of a children list. Without that mechanism, we would need to do something similar to this:

```csharp
var someLiElements = new List<Li>{
    _<Li>(3),
    _<Li>(4),
    _<Li>(5),
};

_<Ul>(
    new Element[]{
      _<Li>(1),
    }
    .Concat(someLiElements)
    .Concat(
      new Element[]{
        _<Li>(6),
        _<Li>(7)
      }
    )
); 
```

The above example would produce the same results, but wouldn't be as short and easy to read as the one with the `Fragment` element.

## Return Multiple Elements In Components

You might have noticed that the `Render` method only allows to return one `Element`, and there are no overrides to return multiple elements.

There will be scenarios where you want your components to return multiple elements without a parent, that's where `Fragment` come in handy.

Let's say, for example, that we have a large menu and our UI framework wants all menu items to be direct children of the menu root.

**MyLargeMenu.cs**

```csharp
public sealed class MyLargeMenu : ComponentElement {
    protected override Element Render(IElementAttributes props) 
        => _<Menu>(
          _<Li>(_<A>(new Attr { Href = "/somewhere1" }, "Somewhere 1")),
          _<Li>(_<A>(new Attr { Href = "/somewhere2" }, "Somewhere 2")),
          _<Li>(_<A>(new Attr { Href = "/somewhere3" }, "Somewhere 3")),
          _<Li>(_<A>(new Attr { Href = "/somewhere4" }, "Somewhere 4")),

          _<Li>(_<A>(new Attr { Href = "/nowhere1" }, "Nowhere 1")),
          _<Li>(_<A>(new Attr { Href = "/nowhere2" }, "Nowhere 2")),
          _<Li>(_<A>(new Attr { Href = "/nowhere3" }, "Nowhere 3")),

          _<Li>(_<A>(new Attr { Href = "/elsewhere1" }, "Elsewhere 1")),
          _<Li>(_<A>(new Attr { Href = "/elsewhere2" }, "Elsewhere 2")),
        )
}
```

The above example would produce:

```html
<ul>
  <li>
    <a href="/somewhere1">Somewhere 1</a>
    <a href="/somewhere2">Somewhere 2</a>
    <a href="/somewhere3">Somewhere 3</a>
    <a href="/somewhere4">Somewhere 4</a>
    <a href="/nowhere1">Nowhere 1</a>
    <a href="/nowhere2">Nowhere 2</a>
    <a href="/nowhere3">Nowhere 3</a>
    <a href="/elsewhere1">Elsewhere 1</a>
    <a href="/elsewhere2">Elsewhere 2</a>
  </li>
</ul>
```

Now, for the sake of organizing our code, we decided to group the items in different components, but, as said before, our UI framework wants all menu items to be direct children of the menu root, yet, our components can only return one element at a time, forcing us to give the menu items in each group a parent.

That's where `Fragment` comes to the rescue. Let's create the three menu item groups:

**SomewhereItems.cs**

```csharp
public sealed class SomewhereItems : ComponentElement {
    protected override Element Render(IElementAttributes props) 
        => _(
          _<Li>(_<A>(new Attr { Href = "/somewhere1" }, "Somewhere 1")),
          _<Li>(_<A>(new Attr { Href = "/somewhere2" }, "Somewhere 2")),
          _<Li>(_<A>(new Attr { Href = "/somewhere3" }, "Somewhere 3")),
          _<Li>(_<A>(new Attr { Href = "/somewhere4" }, "Somewhere 4")),
        )
}
```

**NowhereItems.cs**

```csharp
public sealed class NowhereItems : ComponentElement {
    protected override Element Render(IElementAttributes props) 
        => _(
          _<Li>(_<A>(new Attr { Href = "/nowhere1" }, "Nowhere 1")),
          _<Li>(_<A>(new Attr { Href = "/nowhere2" }, "Nowhere 2")),
          _<Li>(_<A>(new Attr { Href = "/nowhere3" }, "Nowhere 3")),
        )
}
```

**ElsewhereItems.cs**

```csharp
public sealed class ElsewhereItems : ComponentElement {
    protected override Element Render(IElementAttributes props) 
        // Using _<Fragment> is basically the same as using _().
        => _<Fragment>(
          _<Li>(_<A>(new Attr { Href = "/elsewhere1" }, "Elsewhere 1")),
          _<Li>(_<A>(new Attr { Href = "/elsewhere2" }, "Elsewhere 2")),
        )
}
```

Then, let's use our new components:

**MyLargeMenu.cs**

```csharp
public sealed class MyLargeMenu : ComponentElement {
    protected override Element Render(IElementAttributes props) 
        => _<Menu>(
            _<SomewhereItems>(),
            _<NowhereItems>(),
            _<ElsewhereItems>()
        )
}
```

Thanks to the fact that the three elements return fragments containing the actual items, the result would be the exact same as the original implementation:

```html
<ul>
  <li>
    <a href="/somewhere1">Somewhere 1</a>
    <a href="/somewhere2">Somewhere 2</a>
    <a href="/somewhere3">Somewhere 3</a>
    <a href="/somewhere4">Somewhere 4</a>
    <a href="/nowhere1">Nowhere 1</a>
    <a href="/nowhere2">Nowhere 2</a>
    <a href="/nowhere3">Nowhere 3</a>
    <a href="/elsewhere1">Elsewhere 1</a>
    <a href="/elsewhere2">Elsewhere 2</a>
  </li>
</ul>
```

## Related
* [[Conditional rendering with (boolean, Element) tuples.|Conditional-rendering-with-tuples]]