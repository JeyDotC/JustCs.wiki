The `Attrs` record is a helper implementation of `IElementAttributes` interface.

It is just a huge record with all officially known HTML attributes as properties (plus, the DataSet, Aria and lodash special attributes). 

Its main purpose is to give some autocomplete support while writing HTML elements.

Some attributes are set to special types to help you set their values when they're somehow limited in scope. 

For example, the `Dir` property is of type `JeyDotC.JustCs.Html.Attributes.DirValues` which is an enum with the currently accepted values for the `dir` HTML attribute (ltr, rtl and auto), the `Tabindex` attribute is an **int** and `Disabled` is a **boolean**.

All those attributes are rendered by the HTML renderer just as detailed in the [[Element Attributes|Element-Attributes]] page.

Also, every property is Nullable, which means that, when omitting them, they'll be set to null, thus, not rendered.

## Why a record?

Since C# 9, the language supports a new type named **record** which allows to create a reference type that is immutable as structs but still being able to be inherited as classes, basically the best of both worlds.

Records are the prefered way to implement `IElementAttibutes`, though, this is not mandatory, they allow to define your Element and Component attributes in an immutable way, resembling the typical functional way of writing components in react. Also, the posiblity to extend them allow to resemble typescrypt type definitions.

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

As explained in the [[Element Attributes|Element-Attributes]] page, the `DataSet` property is treated different by the HTML renderer. All of its properties will be rendered as data-attributes following these conventions:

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
            currentDate = DateTime.Now
        } 
    }
);
```

The above example would produce something similar to this:

```html
<div data-user-name="John" 
     data-user-last-name="Snow"
     data-alive
     data-current-date="2/21/2022 11:17:11 PM">
</div>
```

## Aria-\* attributes

## Extending Attrs with the low dash (\_) property