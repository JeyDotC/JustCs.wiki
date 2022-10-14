There are plenty of scenarios where an element/component rendering depends on a condition, in order to help with that, you can send a tuple where the first element is a boolean indicating if the element will render, and the element itself.

Example:

```csharp
_<Menu>(
  _<Li>(_<A>(new Attrs { Href = "/Home" }), "Home"),

  (userIsLoggedIn, _<Li>(_<A>(new Attrs { Href = "/Logout" }), "Logout")),

  (!userIsLoggedIn, _<Li>(_<A>(new Attrs { Href = "/Login" }), "Login"))
);
```

In the above example, the Login or Logout link will show depending on the user being logged in or not.

The same result can be achieved by just using a ternary operator, using one solution or another is basically a matter of taste.

## Tuples with deferred rendering

Probably, a more useful way to use the tuples is to use their deferred rendering variant. 

In this case, the second member is a delegate returning an element instead of the element itself. 

Let's imagine we have an expensive component and we only want to use it when we're sure we need it:

```csharp
_<Div>(
  // The Func won't be called unless someCondition is true.
  (someCondition, () => _<ExpensiveComponent>()
);
```

The main different between this example and the previous one, is that, in the `(boolean, Element)` variant, the Element is created, all we do in that case is decide if we include it in the child list or not. But for the `(boolean, Func<Element>)` variant we don't call the delegate unless the boolean is true, which assures the Element won't be instantiated at all unless it will be actually rendered.

## Related
* [[The built-in elements]]