The essential unit of any JustCs view are the Elements.

An Element is nothing but a simple object that represents a node with its children and attributes, like a DOM tree, but way simpler. 

JustCs traverses a tree structure composed of Elements and generates an HTML string out of it.

Actually, you could create an elements tree by just instantiating the different elements and settings their children and attributes.

But that would be a bit cumbersome and, if you're not careful enough, difficult to read.

Here's where components come in handy. They're thought as a convenient way to build the Elements tree, all you need to do is extend and implement the `ComponentElement` (or `ComponentElement<>`) class.

## The structure of a Component

First, lets create the simplest possible component, a hello world:

HelloWorld.cs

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

For our example we used this override of the method: `Element _<TElement>(params Element[] children)`.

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
<h1>Hello World</html>
```

## Sending attributes

## Composing components

## The Children property