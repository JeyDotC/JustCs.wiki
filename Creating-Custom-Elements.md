There could be a moment when we need to create a custom Element, for example, there might be a new element not yet supported by your installed version of JustCs or your app might be using web components.

Unlike Components, Elements will be rendered directly by the render system into HTML based on its Tag, Attributes and Children. For that reason, they have no `Render` method, they just exist to specify the necessary info to write an HTML element.

## The parts of a custom Element

All elements have 4 properties that indicate JustCs how to convert them into HTML:

* **The Tag:** Which tells JustCs what tag to use.
* **The Attributes:** Which tells JustCs what attributes the element has.
* **The Children:** Which tells JustCs to render children under this element.
* **The SelfClosed indicator:** Which tells JustCs if the element accept children or not.

Since **Children** and **Attributes** will totally be out of your control, you only need to worry about two aspects of the element: The Tag and if the element accepts children.

Let's see an example of an element that accepts children:

```csharp
public sealed class MyCustomElement : Element
{
    public override string Tag => "my-custom-element";
}
```

As you can see, defining an element is pretty simple, all you need to do is extend the `Element` class and override the `Tag` virtual property.

With all that, the above example can be used like any other HTML element:

```csharp
_<MyCustomElement>(new Attrs { Id = "the-element" },
  _<Div>()
);
```

Which would produce this:

```html
<my-custom-element id="the-element">
  <div></div>
</my-custom-element>
```

> **WARNING:** Until version 1.0.3, the Tag property is **not validated**, that means that you (or any components provider) could return any string. 
>
> This has been fixed in version 1.1.0, from this version onwards, invalid tags will cause an InvalidOperationException.
> 
> Valid tags are comprised of at least 1 letter, followed by any combination of letters, numbers and dashes (-). No spaces or special characters allowed.

### Defining Childless Elements

In order to make our element ignore children, all we need to do is override the `SelfClosed` property:

```csharp
public sealed class ChildlessElement : Element
{
    public override string Tag => "childless-element";

    public override bool SelfClosed => true;
}
```

By overriding the `SelfClosed` property and returning **true**, we tell JustCs to never render any children of the element. Then, we can use the element like this:

```csharp
_<ChildlessElement>(new Attrs { Id = "the-element" });
```

Which would produce this:

```html
<childless-element id="the-element" />
```

## Limitations

Custom elements, yet being simple to implement, are very limited in terms of how they will render, specially because you don't have control on what attributes or children (beyond deciding if to render them or not) to display. 

Custom elements are **not an alternative to Components**, but a way to support future HTML tags and Web Components.

## Related
* [[The Text element and implicit conversions]]