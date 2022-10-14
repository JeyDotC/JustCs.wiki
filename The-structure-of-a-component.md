The essential unit of any JustCs view are the Elements.

An Element is nothing but a simple object that represents a node with its children and attributes, like a DOM tree, but way simpler. 

JustCs traverses a tree structure composed of Elements and generates an HTML string out of it.

Actually, you could create an elements tree by just instantiating the different elements and settings their children and attributes.

But that would be a bit cumbersome and, if you're not careful enough, difficult to read.

Here's where components come in handy. They're thought as a convenient way to build the Elements tree, all you need to do is extend and implement the `ComponentElement` (or `ComponentElement<>`) class.

## The structure of a Component

First, lets create the simplest possible component, a hello world:

**HelloWorld.cs**

```csharp
// Import the basic classes such as ComponentElement and IElementAttributes.
using JeyDotC.JustCs;
// Import the standard HTML element suite.
using JeyDotC.JustCs.Html;

namespace MyApp {

    sealed class HelloWorld : ComponentElement 
    {
        protected override Element Render(IElementAttributes props) => 
            _<H1>("Hello World");
    }
}
```

In the above example we're just creating a class that inherits from `ComponentElement` and implements its abstract `Render` method. 

The implementation of `Render` will receive an instance of `IElementAttributes`, which is just a marker interface, it can actually be **anything** implementing that interface or null, and it must return an `Element` instance.

As you may have noticed, in order to return an element instance, we haven't instantiated it with `new`, we just used the low dash (\_) method. This one is a factory method meant to help in making the elements instantiation resemble HTML markup, among other things that we'll discuss in detail at [[The low dash (\_) method|The-low-dash-method]] page.

For now, all you need to know is that, the (\_) method allows to instantiate Elements (including ComponentElements) by just telling it the element type, the attributes (if any) and the children (if any).

For our example we used this override of the method: [[`Element _<TElement>(params Element[] children)`|Lodash-Elements-without-attributes-but-with-children]].

So, this:

```csharp
protected override Element Render(IElementAttributes props) => 
            _<H1>("Hello World");
```

Is the same as this:

```csharp
protected override Element Render(IElementAttributes props) => 
            new H1
            { 
              Children = new Element[] { "Hello World" }
            };
```

Both of the above examples are valid ways to build elements, but the one with low dash is shorter and more HTML-ish.

> **Note:** The strings (and other primitives) are converted into Text elements, see [[The Text element and implicit conversions]] for details.

Finally, to display your component at the `Controller` all you need to do is to create a new `View<>` instance telling it to render it:

**MyPageController.cs**

```csharp
[ApiController]
[Route("[controller]")]
public class MyPageController : ControllerBase
{
    [HttpGet]
    public IView Index() => new View<HelloWorld>();
}
```

The result of the above will be this:

```html
<h1>Hello World</h1>
```

## Sending attributes

You can feed a Component (and actually anything that descends from Element) with attributes. These can be any object that implements the `IElementAttributes` interface.

Let's go back to our HelloWorld component and make it request an attribute:

**HelloWorld.cs**

```csharp
// ...
record SomeAttributes : IElementAttributes 
{
      public string Name { get; init; }
}

sealed class HelloWorld : ComponentElement 
{
    protected override Element Render(IElementAttributes props) => 
        _<H1>("Hello ", (props as SomeAttributes)?.Name);
}
```

In this example, we have created a new record which implements IElementAttributes (classes and structs are also valid), and we gave it a property: `Name`.

At our Render method, the props parameter will (probably) contain an instance of our `SomeAttributes` record, all we need to do is to unbox it from the props object and access its `Name` attribute.

At our Controller we then can just send an instance of the `SomeAttributes` record.

**MyPageController.cs**

```csharp
[ApiController]
[Route("[controller]")]
public class MyPageController : ControllerBase
{
    [HttpGet]
    public IView Index() => new View<HelloWorld>(new SomeAttributes{
        Name = "Craig"
    });
}
```

The result of the above will be this:

```html
<h1>Hello Craig</h1>
```

## Attributes for Elements

Elements can receive attributes too with the same rules as components. Don't worry about having to create a new class/struct/record for that, there's a record to cover that need: `Attrs`.

Let's say we want to add an `id` and a `class` to our `<h1>` element. All we need to do, is to import the `Attrs` record and send it as first parameter in the (\_) function:

**HelloWorld.cs**

```csharp
using JeyDotC.JustCs;
using JeyDotC.JustCs.Html;
// Import the standard HTML attributes helpers.
using JeyDotC.JustCs.Html.Attributes;

namespace MyApp {

    sealed class HelloWorld : ComponentElement 
    {
        protected override Element Render(IElementAttributes props) => 
            _<H1>( 
                new Attrs { Id = "h1-id", Class = "h1-class" },
                $"Hello ", (props as SomeAttributes)?.Name
            );
    }
}
```

In the above example, when we send an implementation of `IElementAttributes`, such as `Attrs`, as the first parameter for the (\_) method, it will get rendered as a series of HTML attributes.

The above example will produce this output:

```html
<h1 id="h1-id" class="h1-class" >Hello Craig</h1>
```

In this case we're using the [[`Element _<TElement>(IElementAttributes? attributes, params Element[] children)`|Lodash-Element-with-attributes-and-children]] override of the (\_) method.

> **Pro tip 1:** The standard HTML elements (discussed with more detail at [[The built-in elements]]) don't have any constraint on the attributes you send, so, you can send any object implementing `IElementAttributes` and all of its properties will be rendered as HTML attributes. The rules on how those properties get rendered are discussed in the [[Element Attributes]] page.

> **Pro tip 2:** The `Attrs` is more like a helper to provide autocomplete for all commonly known HTML attributes. It has some goodies that are discussed in the [[The Attrs record]] page.

## Related
* [[Strongly typed components]]
* [[Composing components]]