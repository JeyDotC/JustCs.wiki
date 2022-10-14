Inspired by the popular npm package [classnames](https://www.npmjs.com/package/classnames), JustCs has its own class names  helper, the `JeyDotC.JustCs.Html.ClassNames` static class.

Its main method is `ClassNames.From()` which receives an arbitrary number of _class specs_ as parameters and returns a single string with all the classes that resulted from processing each _spec_.

To clarify things here are some basic examples:

```csharp
_<Div>(new Attrs
{
  // You can add as many strings as you want.
  Class = ClassNames.From("some-class", "some-other-class"),
});
```

Which produces:

```html
<div class="some-class some-other-class"></div>
```

Null, empty or whitespace are ignored:

```csharp
_<Div>(new Attrs
{
  // Empty, spaces, or null are ignored.
  Class = ClassNames.From("some-class", null, string.Empty, "    ", "some-other-class"),
});
```

The above produces:

```html
<div class="some-class some-other-class"></div>
```

And of course, we have the famous object with property names as classes and boolean value to decide if to render it or not:

```csharp
_<Div>(new Attrs
{
  Class = ClassNames.From("some-class", new {
    foo = true,
    // This one won't render because it's false.
    bar = false,
    // This will be dash-cased and lower cased.
    TextMuted = true
  }),
});
```

The above produces:

```html
<div class="some-class foo text-muted"></div>
```

> Notice that you can mix spec types in the From parameters, that is, you can send strings, followed by objects and so on.

But wait, there are even more available spec structures we'll detail next:

## ClassName spec types

### String

The most basic ones are the string values which are just rendered as-is, unless they're null or white space.

```csharp
_<Div>(new Attrs
{
  // Empty, spaces, or null are ignored.
  Class = ClassNames.From("some-class", null, string.Empty, "    ", "some-other-class and-yet-another"),
});
```

The above produces:

```html
<div class="some-class some-other-class and-yet-another"></div>
```

### Object

The Object spec receives an object which is expected to **only have boolean properties**. When processing it, each property is checked to see if it is true or false. Properties with false value are ignored, and the ones with true, get rendered.

The name is then converted to dash-case and then lower cased.

Example:

```csharp
_<Div>(new Attrs
{
  Class = ClassNames.From(new {
    foo = true,
    // This one won't render because it's false.
    bar = false,
    // This will be dash-cased and lower cased.
    TextMuted = true
  }),
});
```

The above produces:

```html
<div class="foo text-muted"></div>
```

### Tuple (string, boolean)

Instead of working with an object, you can provide tuples where the first value is the class name and the second is a boolean indicating if it should render or not. This allow for names that are not covered by the object spec mechanism.

Example:

```csharp
_<Div>(new Attrs
{
  Class = ClassNames.From(
    ("foo", true),
    // This one won't render because it's false.
    ("bar", false),
    // This will be rendered as-is.
    ("TextMuted", true)
  }),
});
```

The above produces:

```html
<div class="foo TextMuted"></div>
```

Notice that the `TextMuted` class name stays unmodified.

### Tuple of (object, PropertyAsClassBehavior)

You can still send an object and tell ClassNames to render the names just as they're defined by providing tuple with your object as first parameter and the `PropertyAsClassBehavior.AsIs` enum value.

Example:

```csharp
_<Div>(new Attrs
{
  Class = ClassNames.From(
    (new { foo = true, bar = false, TextMuted = true }, PropertyAsClassBehavior.AsIs),
});
```

The above produces:

```html
<div class="foo TextMuted"></div>
```

In this case the TextMuted class name is not modified.

The above is just too long, so, we have an extension method to serve as a shortcut for the above example:

```csharp
_<Div>(new Attrs
{
  Class = ClassNames.From(
    // Shorter and probably clearer than the previous example.
    new { foo = true, bar = false, TextMuted = true }.AsIs(),
});
```

The above produces:

```html
<div class="foo TextMuted"></div>
```

## Related
* [[Styles]]