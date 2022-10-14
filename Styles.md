The Styles helper is a simple static class that works similar to what client-side javascript does with its DOM element.style property, just that, in our case, we just receive an object as input, and translate it to a single CSS string.

The received object is transformed following these rules:

* For each property, we get the name and the value.
* If the value is null or empty, it is ignored.
* The name gets dash-cased and lower cased.
* The value is just converted to string.
* The resulting collection is transformed into a string that looks like CSS.

> **Important notice:** JustCs won't validate anything related to CSS, we'll just blindly render things as provided, so, it is up to you to provide correct values.

Examples:

```csharp
_<Div>(new Attrs {
  Style = Styles.From(new {
    position: "absolute",
    BackgroundColor: "#CCCCFF",
    minHeight: "700px",
    width: 100.Percent(), // Styles provide a few extension methods for units.
  })
});
```

This will produce:

```html
<div style="position: absolute; background-color: #CCCCFF; min-height: 700px; width: 100%"></div>
```

Notice the `100.Percent()` value, it is an extension method that just converts the object to string using `FormattableString.Invariant` and appends `%` at the end.

For now there are just three, we can add more if we see the need to:

```csharp
128.62.Px(); // "128.62px"
128.62.Percent(); // "128.62%"
128.62.Em(); // "128.62em"

// Other values apply too:
"myCoolString".Percent(); // "myCoolString%" <-- Not exactly useful, but allowed.
```

## Related
* [[Attribute Decorators]]