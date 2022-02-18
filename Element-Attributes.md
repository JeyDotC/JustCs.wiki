This section is about how the rendering system deals with **HTML Element attributes** (Component attributes are a component's business).

As we've mentioned before, HTML attributes accept **anything** that implements the `IElementAttributes` marker interface. It means that the rendering system sees the `Attributes` property of the `Element` instances just as **objects**, and proceeds to convert them into HTML attributes.

So, the process for rendering the attributes is as follows:

## Rendering Attributes

For each property in the attributes object, we take the name and the value:

### Rendering the value

If the value is **null** or **boolean false**, the property is Not rendered.

If the value is **boolean true**, only the name is rendered, this is useful for values which mere presence cause any effect, e.g. `disabled`. The output would look like this: `<button disabled></button>`.

If the value is an **enum**, it is converted to string (which results in the enum value name) and lower-cased. Then, it is rendered as a regular value.

Example:

```csharp
enum YesNo {
  Yes,
  No
}

record MyAttr : IElementAttributes {
  public YesNo Answer { get; init; }
}

// At some component:
_<Div>(new MyAttr { Answer = YesNo.Yes });
```

This will output:

```html
<div answer="yes"></div>
```

If the value is anything else, it is just converted to string (by calling its ToString method). Then, all the `"` occurrences are replaced with `&quot;` and the value gets displayed.

Example:

```csharp
// At some component:
_<Input>(new Attrs { Placeholder = "Add some \"cool text\" here" }});
```

This will output:

```html
<input placeholder="Add some &quot;cool text&quot; here" />
```

### Rendering the name

All names, except for the special attributes detailed further in this page, are just lower cased, there's a few exceptions which are:

* `HttpEquiv` which is rendered as `http-equiv`.
* `AcceptCharset` which is rendered as `accept-charset`.

Example:

```csharp
record MyAttr : IElementAttributes {
  public string HttpEquiv { get; init; }

  // Notice that this property has different casing.
  public string acceptCharset { get; init; }

  public string Class { get; init; }

  public string ID { get; init; }
}

// At some component:
_<Div>(new MyAttr { HttpEquiv = "content-type", acceptCharset="utf8", Class = "text-right", ID="1" }});
```

This would produce:

```html
<div http-equiv="content-type" accept-charset="utf8" class="text-right" id="1"></div>
```

Notice that attribute names are case-insensitive, so, id, ID, Id are treated the same, just like HttpEquiv or httpequiv or HTTPEquiv.

> **Important Note:** The above convention might change depending on what solution we take for issue [#8](https://github.com/JeyDotC/JustCs/issues/8), the change will be in place by version 1.1 (in development at the writing of this page).

## The special attributes

There are three special attributes which are treated different than the regular ones:

* DataSet.
* Aria.
* (\_).

If you provide these attributes to an Element, the HTML renderer will work differently for them.

> **Note:** Those attribute names are also case-insensitive, so, DataSet, DATASET or dataset will have the same effect during rendering.

### Dataset

This attribute allows to add `data-*` attributes to the element. 

When the renderer finds it, it will traverse its properties and render them as attributes with the same rules as the previous section, but with two main differences:

1. The name will be dash-cased then lower-cased, instead of just lower-cased.
2. The name will be prepended with `data-` prefix.

Example:

```csharp
// At some component:
_<Div>(new Attrs { DataSet = new { userId = "123", UserName = "Andrew" } });
```

This would produce:

```html
<div data-user-id="123" data-user-name="Andrew"></div>
```

### Aria

This attribute is pretty similar to `DataSet`, it basically causes the same effect, but, instead of the `data-*` prefix, it adds an `aria-*` to the attribute name. Also, the name won't be dash-cased (This might change after fixing Issue [#8](https://github.com/JeyDotC/JustCs/issues/8)).

```csharp
record MyAttr : IElementAttributes {
  public object Aria { get; init; }
}

// At some component:
_<Div>(new MyAttr { Aria = new { AutoComplete = "inline" }});

// The same as above, but using the built-in AriaAttrs class.
_<Div>(new Attrs { Aria = new AriaAttrs { Autocomplete = AriaAutoCompleteValues.Inline }});
```

This would produce:

```html
<div aria-autocomplete="inline"></div>
<div aria-autocomplete="inline"></div>
```

### (\_) Property AKA Spread operator

This property allows to extend an existing attributes object without inheriting from it, it is treated the same as DataSet, just that nothing is prepended to the attribute name.

```csharp
record MyAttr : IElementAttributes {
  public string Id { get; init; }
  // You can just define a property with the _ name.
  public Attrs _ { get; init; }
}

// At some component:
_<Div>(new MyAttr { Id="some-div", _ = new Attrs { Class="classy", Style="display: inline-block" } });

// The same as above, but using the built-in Attrs class which already has the _ property.
_<Div>(new Attrs { Id="some-div", _ = new Attrs { Class="classy", Style="display: inline-block" } });
```

The above would produce: 

```html
<div id="some-div" class="classy" style="display: inline-block"></div>
```

> **IMPORTANT NOTE:** Currently, JustCs allows repeated attributes, so, if you include, in the (\_) property, an attribute that has been already defined, it will get repeated. This might change depending on the results of issue [#9](https://github.com/JeyDotC/JustCs/issues/9).

