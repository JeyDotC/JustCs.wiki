Components are not only the primary way to create views, but also a way to encapsulate repetitive markup.

For that reason, the (\_) method supports components too, just that the renderer treats them slightly different, instead of just rendering them into HTML, it will invoke their Render method and then convert the result into HTML.

Let's see an example, let's imagine we want to show a list of users displayed as cards:

**UserCard.cs**

```csharp
//...
record UserCardProps : IElementAttributes {
    public User User { get; init; }
}

public sealed class UserCard : ComponentElement<UserCardProps> {

    protected override Element Render(UserCardProps props) => 
        _<Div>(new Attrs { Class = "card" },
            _<Div>(new Attrs { Class = "card-header" }, props.User.FullName),
            _<Div>(new Attrs { Class = "card-body" },
                _<Img>(new Attrs { Src = props.User.PictureUrl, Class = "card-picture" }),
                _<P>(new Attrs { Class = "card-summary" }, props.User.Bio)
            )
        );
}
```

> In this example we're making lots of assumptions, like, we have stylings for card-\* css classes and there's some `User` entity with certain attributes, the important thing is that this is a component to display an individual user.

Now, in our view we want to display a List of users, so, all we need to do is to create a component that requires a list of users and displays them as `UserCards`.

**UserList.cs**

```csharp
//...
record UserListProps : IElementAttributes {
    public IEnumerable<User> Users { get; init; }
}

public sealed class UserList : ComponentElement<UserListProps> {

    protected override Element Render(UserListProps props) => 
        _<Div>(new Attrs { Class = "user-list" },
            _<H1>("List of Users!"),
            _<Div>(
                // Here we convert our list of users into UserCards.
                props.Users.Select(
                  // We can use the _<> function to create components.
                  user => _<UserCard>(new UserCardProps{ User = user })
                )
            )
        );
}
```

For a list of three users, the output would be something similar to this:

```html
<div class="user-list">
  <h1>List of Users!</h1>
  <div>

    <div class="card">
      <div class="card-header">John Smith</div>
      <div class="card-body">
        <img src="/images/profiles/123.png" class="card-picture" />
        <p class="card-summary">
        Loren Ipsum dolor sit, amet.
        </p>
      </div>
    </div>

    <div class="card">
      <div class="card-header">Jane Smith</div>
      <div class="card-body">
        <img src="/images/profiles/456.png" class="card-picture" />
        <p class="card-summary">
        Loren Ipsum dolor sit, amet.
        </p>
      </div>
    </div>

    <div class="card">
      <div class="card-header">Craig Smith</div>
      <div class="card-body">
        <img src="/images/profiles/789.png" class="card-picture" />
        <p class="card-summary">
        Loren Ipsum dolor sit, amet.
        </p>
      </div>
    </div>
  </div>
</div>
```

> **Note:** The actual string output won't be formatted, the above is an illustrative example.

As you can see, we can use (\_) method to create components too, that's because HTML elements and Component elements extend the same class. Yet, as we said before, they're treated differently.

During render, Component elements are not directly converted into HTML. Instead, their Render method get invoked, in which case, the element they return is rendered as HTML.
 
The render method will continue to call the Render method as long as the returned value still being a Component, this allows you to return deep components that return components.

One last thing you can notice is the fact that we're not sending the elements as parameters, but as an IEnumerable, which is supported by [[this (\_) override|Lodash-Provide-Children-with-IEnumerable]].

> **Pro tip:** We could display the list without wrapping it under an element by using the `Fragment` element or using the (\_) method without type parameter (see the [[Fragment element|Lodash-The-Fragment-element]] section for details).

## The Children property

There are times when you want your component's users to be able to provide children so they can be rendered or even pre-processed upon rendering.

For that, components have the `Children` property available. That property will contain the child elements provided when instantiating the component.

For components created via (\_) method, this mean that all child elements provided will be set into the `Children` property.

Let's see an example. Let's create a generic component out of our UserCards.

**Card.cs**

```csharp
//...
record CardProps : IElementAttributes {
    public string Title { get; init; }
    public string PictureUrl { get; init; }
}

public sealed class Card : ComponentElement<CardProps> {

    protected override Element Render(CardProps props) => 
        _<Div>(new Attrs { Class = "card" },
            _<Div>(new Attrs { Class = "card-header" }, props.Title),

            _<Div>(new Attrs { Class = "card-body" },
                _<Img>(new Attrs { Src = props.PictureUrl, Class = "card-picture" }),
                // Here we just render the children.
                _<Div>(new Attrs { Class = "card-content" }, Children)
            )
        );
}
```

As you can see in the example above, the Children property is available as an `IEnumerable<Element>` which you can send as children for other elements.

Then you can change your UserCard element to look something like this:

**UserCard.cs**

```csharp
//...
record UserCardProps : IElementAttributes {
    public User User { get; init; }
}

public sealed class UserCard : ComponentElement<UserCardProps> {

    protected override Element Render(UserCardProps props) => 
        _<Card>(new CardProps 
            {  
                Title = props.User.FullName, 
                PictureUrl = props.User.PictureUrl, 
            }
            // Any child element we add from this parameter onwards,
            // Will be rendered as a child of the `.card-content` div.
            _<P>(props.User.Bio)
        );
}
```

This would produce something like this:

```html
<div class="card">
  <div class="card-header">John Smith</div>
  <div class="card-body">
    <img src="/images/profiles/123.png" class="card-picture" />
    <div class="card-content">
      <p>Loren Ipsum dolor sit, amet.</p>
    </div>
  </div>
</div>
```

As you can see, you can just send child elements to a component as with any HTML element. But it is on the component to decide where and IF to render those.

Also, since Children property is an IEnumerable, you can apply any Linq operations to it, like Select to transform them or Where to filter them.

## Conclusion

Composing elements is basically as simple as composing regular HTML elements, your component can return other components, you can send components as children and you can render any children sent to you.

Now, it's time to explore all the [[(\_) overrides|Lodash]].

## Related
* [[The low dash (\_) method (aka: element factory)|Lodash]]