JustCs provides most known HTML elements so they can be easily instantiated through (\_) method. They're all under the `JeyDotC.JustCs.Html` namespace.

They're usually really simple, just an element with attributes and children, yet, there's a few things you might want to know about them:

## They're not tied to the Attrs record

The render system is designed in a way that Element attributes only need to implement `IElementAttributes` interface. That is, when generating the HTML, the system will just list all the attributes' properties and write them as HTML attributes (se [[Element-Attributes]] page for details).

The important thing is that using the `Attrs` record is not mandatory when creating elements, it exists mostly as a helper to have some sort of autocomplete at hand. 

For that reason, this:

```csharp
public sealed class MyAttributes : IElementAttributes
{
    public string Name { get; init; }
}

_<Input>(new MyAttributes { Name = "Foo" });
```

Produces the exact same result as this:

```csharp
_<Input>(new Attrs { Name = "Foo" });
```

The attributes object can be a **class**, **struct** or **record**, there are no constraints on that.

## They don't have attribute name restrictions

The render system won't validate anything related to the attribute names, that means, you can set attributes that don't belong to the element (e.g. `colspan` in a `<div>`) or attributes not specified in the HTML standard at all (e.g. `arbitrary`).

Just have into account that all attributes will be transformed from _PascalCase_ to _Dash-Case_ and then lower-cased (e.g. `MyAttribute` will become `my-attribute`).

See [[Element Attributes]] for details.

## Attribute values are "sanitized"

As of current version, if an attribute value contains `"` characters, all occurrences will be automatically transformed into `&quote;` (e.g. `Name="Malicious \" disabled"` will be rendered as `name="Malicious &quote; disabled"`).

## Not all elements accept children

There are elements in HTML (e.g. `<input />` or `<meta />`) that don't accept children. For those elements, **any children sent to them is ignored during rendering**.

Below there's a list of all elements supported by JustCs indicating if they accept children or not:

## The list of all elements

| Class | Element | Accept Children |
|-------|---------|----------------:|
| `A` | `<a></a>` | Yes |
| `Abbr` | `<abbr></abbr>` | Yes |
| `Acronym` | `<acronym></acronym>` | Yes |
| `Address` | `<address></address>` | Yes |
| `Applet` | `<applet></applet>` | Yes |
| `Area` | `<area></area>` | Yes |
| `Article` | `<article></article>` | Yes |
| `Aside` | `<aside></aside>` | Yes |
| `Audio` | `<audio></audio>` | Yes |
| `B` | `<b></b>` | Yes |
| `Base` | `<base></base>` | Yes |
| `Basefont` | `<basefont></basefont>` | Yes |
| `Bb` | `<bb></bb>` | Yes |
| `Bdo` | `<bdo></bdo>` | Yes |
| `Big` | `<big></big>` | Yes |
| `Blockquote` | `<blockquote></blockquote>` | Yes |
| `Body` | `<body></body>` | Yes |
| `Br` | `<br />` | **No** |
| `Button` | `<button></button>` | Yes |
| `Canvas` | `<canvas></canvas>` | Yes |
| `Caption` | `<caption></caption>` | Yes |
| `Center` | `<center></center>` | Yes |
| `Cite` | `<cite></cite>` | Yes |
| `Code` | `<code></code>` | Yes |
| `Col` | `<col></col>` | Yes |
| `Colgroup` | `<colgroup></colgroup>` | Yes |
| `Command` | `<command></command>` | Yes |
| `Datagrid` | `<datagrid></datagrid>` | Yes |
| `Datalist` | `<datalist></datalist>` | Yes |
| `Dd` | `<dd></dd>` | Yes |
| `Del` | `<del></del>` | Yes |
| `Details` | `<details></details>` | Yes |
| `Dfn` | `<dfn></dfn>` | Yes |
| `Dialog` | `<dialog></dialog>` | Yes |
| `Dir` | `<dir></dir>` | Yes |
| `Div` | `<div></div>` | Yes |
| `Dl` | `<dl></dl>` | Yes |
| `Dt` | `<dt></dt>` | Yes |
| `Em` | `<em></em>` | Yes |
| `Embed` | `<embed></embed>` | Yes |
| `Eventsource` | `<eventsource></eventsource>` | Yes |
| `Fieldset` | `<fieldset></fieldset>` | Yes |
| `Figcaption` | `<figcaption></figcaption>` | Yes |
| `Figure` | `<figure></figure>` | Yes |
| `Font` | `<font></font>` | Yes |
| `Footer` | `<footer></footer>` | Yes |
| `Form` | `<form></form>` | Yes |
| `Frame` | `<frame></frame>` | Yes |
| `Frameset` | `<frameset></frameset>` | Yes |
| `H1` | `<h1></h1>` | Yes |
| `H2` | `<h2></h2>` | Yes |
| `H3` | `<h3></h3>` | Yes |
| `H4` | `<h4></h4>` | Yes |
| `H5` | `<h5></h5>` | Yes |
| `H6` | `<h6></h6>` | Yes |
| `Head` | `<head></head>` | Yes |
| `Header` | `<header></header>` | Yes |
| `Hgroup` | `<hgroup></hgroup>` | Yes |
| `Hr` | `<hr />` | **No** |
| `Html` | `<html></html>` | Yes |
| `I` | `<i></i>` | Yes |
| `Iframe` | `<iframe></iframe>` | Yes |
| `Img` | `<img />` | **No** |
| `Input` | `<input />` | **No** |
| `Ins` | `<ins></ins>` | Yes |
| `Isindex` | `<isindex></isindex>` | Yes |
| `Kbd` | `<kbd></kbd>` | Yes |
| `Keygen` | `<keygen></keygen>` | Yes |
| `Label` | `<label></label>` | Yes |
| `Legend` | `<legend></legend>` | Yes |
| `Li` | `<li></li>` | Yes |
| `Link` | `<link />` | **No** |
| `Map` | `<map></map>` | Yes |
| `Mark` | `<mark></mark>` | Yes |
| `Menu` | `<menu></menu>` | Yes |
| `Meta` | `<meta />` | **No** |
| `Meter` | `<meter></meter>` | Yes |
| `Nav` | `<nav></nav>` | Yes |
| `Noframes` | `<noframes></noframes>` | Yes |
| `Noscript` | `<noscript></noscript>` | Yes |
| `Object` | `<object></object>` | Yes |
| `Ol` | `<ol></ol>` | Yes |
| `Optgroup` | `<optgroup></optgroup>` | Yes |
| `Option` | `<option></option>` | Yes |
| `Output` | `<output></output>` | Yes |
| `P` | `<p></p>` | Yes |
| `Param` | `<param></param>` | Yes |
| `Pre` | `<pre></pre>` | Yes |
| `Progress` | `<progress></progress>` | Yes |
| `Q` | `<q></q>` | Yes |
| `Rp` | `<rp></rp>` | Yes |
| `Rt` | `<rt></rt>` | Yes |
| `Ruby` | `<ruby></ruby>` | Yes |
| `S` | `<s></s>` | Yes |
| `Samp` | `<samp></samp>` | Yes |
| `Script` | `<script></script>` | Yes |
| `Section` | `<section></section>` | Yes |
| `Select` | `<select></select>` | Yes |
| `Small` | `<small></small>` | Yes |
| `Source` | `<source></source>` | Yes |
| `Span` | `<span></span>` | Yes |
| `Strike` | `<strike></strike>` | Yes |
| `Strong` | `<strong></strong>` | Yes |
| `Style` | `<style></style>` | Yes |
| `Sub` | `<sub></sub>` | Yes |
| `Sup` | `<sup></sup>` | Yes |
| `Table` | `<table></table>` | Yes |
| `Tbody` | `<tbody></tbody>` | Yes |
| `Td` | `<td></td>` | Yes |
| `Textarea` | `<textarea></textarea>` | Yes |
| `Tfoot` | `<tfoot></tfoot>` | Yes |
| `Th` | `<th></th>` | Yes |
| `Thead` | `<thead></thead>` | Yes |
| `Time` | `<time></time>` | Yes |
| `Title` | `<title></title>` | Yes |
| `Tr` | `<tr></tr>` | Yes |
| `Track` | `<track></track>` | Yes |
| `Tt` | `<tt></tt>` | Yes |
| `U` | `<u></u>` | Yes |
| `Ul` | `<ul></ul>` | Yes |
| `Variable` | `<variable></variable>` | Yes |
| `Video` | `<video></video>` | Yes |
| `Wbr` | `<wbr></wbr>` | Yes |