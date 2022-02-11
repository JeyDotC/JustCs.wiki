Components are not only the primary way to create views, but also a way to encapsulate repetitive markup.

For that reason, the (\_) method supports components too, just that it treats them slightly different, instead of just adding them to the tree, it will invoke its Render method and add the result to the tree.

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

In this example we're making lots of assumptions, like, we have stylings for card-\* css classes and there's some `User` entity with certain attributes, the important thing is that this is a component to display an individual user.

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

During render, Component elements are not directly added to the tree. Instead, their Render method get invoked, in which case, the elements they return are the ones added to the tree.
 
The render method will continue to call the Render method as long as the returned value still being a Component, this allows you to return deep components that return components.

One last thing you can notice is the fact that we're not sending the elements as parameters, but as an IEnumerable, which is supported by [[this (\_) override|Lodash-Provide-Children-with-IEnumerable]].

> **Pro tip:** We could display the list without wrapping it under an element by using the `Fragment` element or using the (\_) method without type parameter (see the [[Fragment element|Lodash-The-Fragment-element]] section for details).

## The Children property