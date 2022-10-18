One of the most powerful features available since v1.2 is Attributes Decorators. This allows to intercept the attributes object before instantiating components and modify it as needed if applicable.

This is the mechanism behind some optional features like [[Default Values]] and [[Dependency Injection|Service Provider]] which we'll see later.

## How it works

When a component is about to render another component through any of the [[\_ factory methods|Lodash]], the `ComponentElement` class goes through a list of registered decorators and invokes them passing the provided attributes and the Component Type (Not the instance).

Each decorator will return a new, modified or untouched instance of the attributes that will be fed to the next decorator in the list.

Once all decorators are run, the component is instantiated.

> **Note:** The decorators are not run if:
> a. The element to instantiate is directly an Element (e.g A, Div, Table) and not a component.
> b. When instantiating the component through its constructor.

## Registering an Attributes Decorator

To register a decorator, all you need to do is go to your Main function or your Startup class and add this:

```csharp
JustCsSettings.AttributeDecorators.Add(new YourAttributesDecorator());
```

Where `YourAttributesDecorator` is an object that implements the [JeyDotC.JustCs.Configuration.IAttributesDecorator](https://github.com/JeyDotC/JustCs/blob/develop/JeyDotC.JustCs/Configuration/IAttributesDecorator.cs) interface.

Alternatively, you could register a delegate:

```csharp
JustCsSettings.AttributeDecorators.Add(ctx => ctx.Attributes);
```

We'll cover the implementation details in the next section, just have into account this this will internally instantiate a [DelegateAttributesDecorator](https://github.com/JeyDotC/JustCs/blob/develop/JeyDotC.JustCs/Configuration/DelegateAttributesDecorator.cs) object with the given delegate.

> **Important Note:** The AttributesDecorators object is a custom `ISet<IAttributesDecorator>` which has its won rules on the `Add` operation. To know:
> 1. Each instance is distinguished by its Type, so, calling twice on the same instance, or with different instances of the same time, will result on the latter not being added.
> 2. `DelegateAttributesDecorator` Is an exception to the above rule since all delegates are under the same object type, but differ in their delegate implementation.

## Implementing an Attributes Decorator

As said before, to create a decorator, all you need  to do is implement the [JeyDotC.JustCs.Configuration.IAttributesDecorator](https://github.com/JeyDotC/JustCs/blob/develop/JeyDotC.JustCs/Configuration/IAttributesDecorator.cs). 

It is a relatively simple interface with only one method:

```csharp
public interface IAttributesDecorator
{
    public IElementAttributes? Decorate(AttributesContext attributesContext);
}
```

The `attributesContext` parameter is just a struct containing the previous `IElementAttributes` instance (that is, the attributes provided by the user or modified by a previous decorator) and the element that is about to be instantiated.

Based on that information, implementor must return either a new, modified or untouched instance of `IElementAttributes`.

Note that, it is not guaranteed that the attributes will have any value, so, always check for null.

What is guaranteed is that ElementType will refer to a descendant of `ComponentElement` class.

Let's create an example to make things clearer. 

Let's assume we want to provide a GUID to any attributes implementing certain interface, say, `IRequireGuid`.

```csharp
public interface IRequireGuid {
  public Guid Guid { get; set; }
}
```

So, our decorator could look something like this:

```csharp
public sealed class GuidDecorator : IAttributesDecorator {
   public IElementAttributes? Decorate(AttributesContext attributesContext) {
    // Extract values from AttributesContext
    var (attributes, _) = attributesContext;
    
    // If the attributes are not null and implement the expected
    // interface.
    if(attributes is null || attributes is not IRequireGuid) {
      return attributes;
    }

    // If this is the case, we set the value and return the object.
    (attributes as IRequireGuid).Guid = Guid.NewGuid();

    return attributes;
  }
}
```

Then, we can register it:

```csharp
JustCsSettings.AttributeDecorators.Add(new GuidDecorator());
```

Alternatively, you could also just directly implement and register it as a delegate:

```csharp
JustCsSettings.AttributeDecorators.Add((attributesContext) => {
  var (attributes, _) = attributesContext;

  if(attributes is null || attributes is not IRequireGuid) {
    return attributes;
  }

  (attributes as IRequireGuid).Guid = Guid.NewGuid();

  return attributes;
});
```

With this we have a decorator that will check if the provided attributes are of a certain type and modify them in such case.

Now, let's see a few built-in decorators:

* [[Default Values]]
* [[Service Provider (DI)|Service Provider]]

## Related

* [[Default Values]]
* [[Service Provider (DI)|Service Provider]]
* [[ASP.Net Full Setup]]
* [[HttpContextAccessor Decorator]]