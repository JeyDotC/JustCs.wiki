The [JeyDotC.JustCs.Mvc](https://www.nuget.org/packages/JeyDotC.JustCs.Mvc) package has some ASP.MVC specific additions to JustCs which makes using it within the framework way easier:

* [[Setup Method Extensions|ASP.Net Full Setup]]: These allow to integrate JustCs with ASP.Net MVC and adds a few [[Attribute Decorators]].
* [[HttpContextAccessor Decorator]]: This one allows to inject the `HttpContext` object into an attribute's property.
* [[The AntiForgeryToken Component|AntiForgeryToken]]: This is a component that displays an anti-forgery token hidden input, just as the `@Html.AntiForgeryToken()` helper would do.
* [[The MvcView class|MvcView]]: Which allows to return your views as IActionResult instances.

In order to have all of the above available, just follow the instructions of [[ASP.Net Full Setup]].

## Related
* [[ASP.Net Full Setup]]
* [[HttpContextAccessor Decorator]]
* [[AntiForgeryToken]]
* [[MvcView]]