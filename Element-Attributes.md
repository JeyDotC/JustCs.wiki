This section is about how the rendering system deals with **HTML Element attributes** (Component attributes are a component's business).

As we've mentioned before, HTML attributes accept **anything** that implements the `IElementAttributes` marker interface. It means that the rendering system sees the `Attributes` property of the `Element` instances just as **objects**, and proceeds to convert them to HTML attributes.

