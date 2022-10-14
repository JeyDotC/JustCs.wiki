The `Attrs` record is a helper implementation of `IElementAttributes` interface.

It is just a huge record with all officially known HTML attributes as properties (plus, the DataSet, Aria and lodash special attributes). 

Its main purpose is to give some autocomplete support while writing HTML elements.

Some attributes are set to special types to help you set their values when they're somehow limited in scope. 

For example, the `Dir` property is of type `JeyDotC.JustCs.Html.Attributes.DirValues` which is an enum with the currently accepted values for the `dir` HTML attribute (ltr, rtl and auto), the `Tabindex` attribute is an **int** and `Disabled` is a **boolean**.

All those attributes are rendered by the HTML renderer just as detailed in the [[Element Attributes|Element-Attributes]] page.

Also, every property is Nullable, which means that, when omitting them, they'll be set to null, thus, not rendered.

## Why a record?

Since C# 9, the language supports a new type named **record** which allows to create a reference type that is immutable as structs but still being able to be inherited as classes, basically the best of both worlds.

Records are the preferred way to implement `IElementAttributes`, though, this is not mandatory, they allow to define your Element and Component attributes in an immutable way, resembling the typical functional way of writing components in react. Also, the possibility to extend them allow to resemble typeScrypt type definitions.

Here are a few things you can do with the Attrs record:

```csharp
// Use enums on certain values
_<Div>(new Attrs { Role = AriaRoles.Alertdialog });

// Copy and modify a received Attrs value
var attrs = new Attrs { Id = "some-div" };
// The original attrs variable won't be modified.
_<Div>(attrs with { Class = "cool-stuff" });

// Create a component attribute that also accept all other HTML attributes
// NOT RECOMMENDED, prefer composition over this, but still possible.
record MyComponentProps : Attrs {
    public string SomeSpecificProperty { get; init; }
}
```

## Data-\* attributes

In order to set data-attributes, we can assign an arbitrary object to the `DataSet` property.

As explained in the [[Element Attributes|Element-Attributes#Dataset]] section, the `DataSet` property is treated different by the HTML renderer. All of its properties will be rendered as data-attributes following these conventions:

* Each property name will be converted from camelCase or PascalCase into dash-case.
* Each property name will be prepended with the `data-` prefix.
* If a property value is `null` or `boolean false`, it won't be rendered at all.
* If a property value is `boolean true`, it will be rendered without the value, just the name.
* If a property value is an `enum`, the value will be converted to string and lower-cased.
* If a property value is anything else, it will be converted To String and any occurrence of `"` will be converted to `&quot;`.

This is an example of DataSet in action:

```csharp
_<Div>(
    new Attrs 
    { 
        DataSet = new 
        { 
            userName = "John", 
            UserLastName = "Snow", 
            alive = true, 
            Espouse = null, 
            NightWatchMember = false,
            // Don't do this with dates, this is just an example, 
            // convert to string first with a predictable format.  
            currentDate = DateTime.Now,
            Danger = "\"Is in the air.\"",
        } 
    }
);
```

The above example would produce something similar to this:

```html
<div data-user-name="John" 
     data-user-last-name="Snow"
     data-alive
     data-current-date="2/21/2022 11:17:11 PM"
     data-danger="&quot;Is in the air.&quot;">
</div>
```

## Aria-\* attributes

Support for WAI-ARIA attributes is provided through the `Aria` property. In this case, the property is of a specific type: `JeyDotC.JustCs.Html.Attributes.AriaAttrs`.

The `AriaAttrs` record, just as `Attrs`, it is nothing but a helper to provide autocomplete, it is treated just as explained in the [[Element Attributes|Element-Attributes#Aria]] section:

* Each property name will be **lower cased**.
* Each property name will be prepended with the `aria-` prefix.
* If a property value is `null` or `boolean false`, it won't be rendered at all.
* If a property value is `boolean true`, it will be rendered without the value, just the name.
* If a property value is an `enum`, the value will be converted to string and lower-cased.
* If a property value is anything else, it will be converted To String and any occurrence of `"` will be converted to `&quot;`.

Example:

```csharp
_<Input>(
    new Attrs 
    { 
        Aria = new AriaAttrs
        { 
            Label = "some-label"
            Autocomplete = AriaAutoCompleteValues.None,
            Valuemax = 200,

        } 
    }
);
```

The above example would produce something similar to this:

```html
<div aria-label="some-label" aria-autocomplete="none" aria-valuemax="200">
</div>
```

## Extending Attrs with the low dash (\_) property

The low dash (\_) property is thought as a way to extend Attrs capabilities without recurring to inherit from it. 

The main use case scenario is when we need to render a property that is unknown to the Attrs record. This attribute follows the same rules as the Aria property, just that nothing is prepended.

Example: 

```csharp
_<Div>(
    new Attrs 
    { 
        _ = new 
        { 
            userName = "John", 
            UserLastName = "Snow", 
            alive = true, 
            Espouse = null, 
            NightWatchMember = false,
            // Don't do this with dates, this is just an example, 
            // convert to string first with a predictable format.  
            currentDate = DateTime.Now,
            Danger = "\"Is in the air.\"",
        } 
    }
);
```

The above example would produce something similar to this:

```html
<div username="John" 
     userlastname="Snow"
     alive
     currentdate="2/21/2022 11:17:11 PM"
     danger="&quot;Is in the air.&quot;">
</div>
```

### Overriding attr name transform.

When providing values the (\_) property, you might want to override the default behavior (just lowercase the name). To do so, we have two mechanisms:

* The `Attr` annotation.
* The `(value, NameTransform)` tuple.

Let's see each one:

#### The Attr annotation:

To use the Attr annotation, you'll need to create a class and annotate the properties with the desired transform:

```csharp
record MyExtraAttributes {
    
    // Transform to dash-case
    [Attr(NameTransform.DashCase)]
    public string userName { get; init; } 
    
    [Attr(NameTransform.DashCase)]
    public string UserLastName { get; init; } 

    // Default behavior (lowercase)
    public bool alive { get; init; } 
    // Default behavior (lowercase)
    public string Espouse { get; init; } 

    // Transform to dash-case
    [Attr(NameTransform.DashCase)]
    public bool NightWatchMember { get; init; } 
    
    // Transform to dash-case
    [Attr(NameTransform.DashCase)]
    public DateTime currentDate { get; init; } 
    
    // Explicitly lowercase
    [Attr(NameTransform.LowerCase)]
    public string Danger { get; init; } 
}

_<Div>(
    new Attrs 
    { 
        _ = new MyExtraAttributes
        { 
            userName = "John", 
            UserLastName = "Snow", 
            alive = true, 
            Espouse = null, 
            NightWatchMember = false,
            // Don't do this with dates, this is just an example, 
            // convert to string first with a predictable format.  
            currentDate = DateTime.Now,
            Danger = "\"Is in the air.\"",
        } 
    }
);
```

The above example would produce something similar to this:

```html
<div user-name="John" 
     user-last-name="Snow"
     alive
     current-date="2/21/2022 11:17:11 PM"
     danger="&quot;Is in the air.&quot;">
</div>
```

#### The `(value, NameTransform)` tuple.

If you don't want to create a class just to use the `Attr` annotation, you can assign `(value, NameTransform)` tuples to the object values to specify the desired convention.

Let's do the previous example, but providing an arbitrary object:

```csharp
_<Div>(
    new Attrs 
    { 
        _ = new
        { 
            // Transform to dash-case
            userName = ("John", NameTransform.DashCase), 
            // Transform to dash-case
            UserLastName = ("Snow", NameTransform.DashCase), 
            // Default behavior (lowercase)
            alive = true, 
            // Default behavior (lowercase)
            Espouse = null, 
            // Transform to dash-case
            NightWatchMember = (false, NameTransform.DashCase),
            // Transform to dash-case  
            currentDate = (DateTime.Now, NameTransform.DashCase),
            // Explicitly lowercase
            Danger = ("\"Is in the air.\"", NameTransform.LowerCase),
        } 
    }
);
```

The above example would produce something similar to this:

```html
<div user-name="John" 
     user-last-name="Snow"
     alive
     current-date="2/21/2022 11:17:11 PM"
     danger="&quot;Is in the air.&quot;">
</div>
```

## Related
* [[ClassNames]]