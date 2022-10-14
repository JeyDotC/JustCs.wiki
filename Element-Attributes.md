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

By default all names are just lower cased.

> **Note:** There are ways to override the default behavior, we'll see them further in this page.

Example:

```csharp
record MyAttr : IElementAttributes {
  public string Class { get; init; }

  public string ID { get; init; }
}

// At some component:
_<Div>(new MyAttr { Class = "text-right", ID="1" }});
```

This would produce:

```html
<div class="text-right" id="1"></div>
```

Notice that attribute names are case-insensitive, so, id, ID, Id are treated the same.

## The Attr annotation

The `Attr` annotation is the mechanism to allow overriding the default name transform behavior (just lowercase). You can add that annotation to your properties to explicitly tell JustCs how to transform the attribute names.

For now there are two options: LowerCase, which is the default in most scenarios, and DashCase.

Example:

```csharp
record MyAttr : IElementAttributes {
  // Transform this attribute to dash-case
  [Attr(NameTransform.DashCase)]
  public string DashCased { get; init; }

  public string DefaultBehavior { get; init; }

  [Attr(NameTransform.LowerCase)]
  public string ExplicitlyLowerCased { get; init; }
}

// At some component:
_<Div>(new MyAttr { DashCased = "value 1", DefaultBehavior = "value 2", ExplicitlyLowerCased = "value 3" }});
```

This would produce:

```html
<div dash-cased="value 1" defaultbehavior="value 2" explicitlylowercased="value 3"></div>
```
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

This attribute is similar to `DataSet`, it basically causes the same effect, but, instead of the `data-*` prefix, it adds an `aria-*` to the attribute name and it is lowercased instead of dash-cased, which is the default convention.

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

This property allows to extend an existing attributes object without inheriting from it, it is treated the same as `Aria`, just that nothing is prepended to the attribute name.

```csharp
record MyAttr : IElementAttributes {
  public string Id { get; init; }
  // You can just define a property with the _ name.
  public Attrs _ { get; init; }
}

// At some component:
_<Div>(new MyAttr { Id="some-div", _ = new Attrs { Class="classy", Style="display: inline-block" } });

// The same as above, but using the built-in Attrs record which already has the _ property.
_<Div>(new Attrs { Id="some-div", _ = new Attrs { Class="classy", Style="display: inline-block" } });

// The same as above, but setting _ property with an arbitrary object.
_<Div>(new Attrs { Id="some-div", _ = new { Class="classy", Style="display: inline-block" } });
```

The above would produce: 

```html
<div id="some-div" class="classy" style="display: inline-block"></div>
```

### Overriding (\_) name transform

As we explained before, the default behavior is to just lowercase the attribute names. You can use the Attr annotation to override that behavior, but there might be times where you want to override it without creating a new class.

To achieve that, when providing an arbitrary object to the (\_) property, you can assign a tuple to the properties indicating the desired convention like this:

```csharp
_<Div>(new Attrs { 
  Id="some-div", 
  _ = new { 
    DefaultBehavior = "value 1",
    DashCased = ("value 2", NameTransform.DashCase),
    ExplicitlyLowerCased = ("value 3", NameTransform.LowerCase),
  } 
});
```

The above would produce: 

```html
<div id="some-div" dafaultbehavior="value 1" dash-cased="value 2" explicitlylowercased="value 3"></div>
```

## Attribute names cannot be repeated

Since version 1.1, there can only be one of each attribute name, this is case insensitive. In case of repeated attributes, the **last declared** one will be used.

Example:

```csharp
_<Div>(new Attrs { Id="1", _= new { ID="2", id="3", Id="4" } }});
```

This would produce:

```html
<div id="4"></div>
```

## Related
* [[The Attrs record]]