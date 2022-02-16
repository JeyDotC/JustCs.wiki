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
| `A` | `<a></a>` | :heavy_check_mark: |
| `Abbr` | `<abbr></abbr>` | :heavy_check_mark: |
| `Acronym` | `<acronym></acronym>` | :heavy_check_mark: |
| `Address` | `<address></address>` | :heavy_check_mark: |
| `Applet` | `<applet></applet>` | :heavy_check_mark: |
| `Area` | `<area></area>` | :heavy_check_mark: |
| `Article` | `<article></article>` | :heavy_check_mark: |
| `Aside` | `<aside></aside>` | :heavy_check_mark: |
| `Audio` | `<audio></audio>` | :heavy_check_mark: |
| `B` | `<b></b>` | :heavy_check_mark: |
| `Base` | `<base></base>` | :heavy_check_mark: |
| `Basefont` | `<basefont></basefont>` | :heavy_check_mark: |
| `Bb` | `<bb></bb>` | :heavy_check_mark: |
| `Bdo` | `<bdo></bdo>` | :heavy_check_mark: |
| `Big` | `<big></big>` | :heavy_check_mark: |
| `Blockquote` | `<blockquote></blockquote>` | :heavy_check_mark: |
| `Body` | `<body></body>` | :heavy_check_mark: |
| `Br` | `<br />` | :x: |
| `Button` | `<button></button>` | :heavy_check_mark: |
| `Canvas` | `<canvas></canvas>` | :heavy_check_mark: |
| `Caption` | `<caption></caption>` | :heavy_check_mark: |
| `Center` | `<center></center>` | :heavy_check_mark: |
| `Cite` | `<cite></cite>` | :heavy_check_mark: |
| `Code` | `<code></code>` | :heavy_check_mark: |
| `Col` | `<col></col>` | :heavy_check_mark: |
| `Colgroup` | `<colgroup></colgroup>` | :heavy_check_mark: |
| `Command` | `<command></command>` | :heavy_check_mark: |
| `Datagrid` | `<datagrid></datagrid>` | :heavy_check_mark: |
| `Datalist` | `<datalist></datalist>` | :heavy_check_mark: |
| `Dd` | `<dd></dd>` | :heavy_check_mark: |
| `Del` | `<del></del>` | :heavy_check_mark: |
| `Details` | `<details></details>` | :heavy_check_mark: |
| `Dfn` | `<dfn></dfn>` | :heavy_check_mark: |
| `Dialog` | `<dialog></dialog>` | :heavy_check_mark: |
| `Dir` | `<dir></dir>` | :heavy_check_mark: |
| `Div` | `<div></div>` | :heavy_check_mark: |
| `Dl` | `<dl></dl>` | :heavy_check_mark: |
| `Dt` | `<dt></dt>` | :heavy_check_mark: |
| `Em` | `<em></em>` | :heavy_check_mark: |
| `Embed` | `<embed></embed>` | :heavy_check_mark: |
| `Eventsource` | `<eventsource></eventsource>` | :heavy_check_mark: |
| `Fieldset` | `<fieldset></fieldset>` | :heavy_check_mark: |
| `Figcaption` | `<figcaption></figcaption>` | :heavy_check_mark: |
| `Figure` | `<figure></figure>` | :heavy_check_mark: |
| `Font` | `<font></font>` | :heavy_check_mark: |
| `Footer` | `<footer></footer>` | :heavy_check_mark: |
| `Form` | `<form></form>` | :heavy_check_mark: |
| `Frame` | `<frame></frame>` | :heavy_check_mark: |
| `Frameset` | `<frameset></frameset>` | :heavy_check_mark: |
| `H1` | `<h1></h1>` | :heavy_check_mark: |
| `H2` | `<h2></h2>` | :heavy_check_mark: |
| `H3` | `<h3></h3>` | :heavy_check_mark: |
| `H4` | `<h4></h4>` | :heavy_check_mark: |
| `H5` | `<h5></h5>` | :heavy_check_mark: |
| `H6` | `<h6></h6>` | :heavy_check_mark: |
| `Head` | `<head></head>` | :heavy_check_mark: |
| `Header` | `<header></header>` | :heavy_check_mark: |
| `Hgroup` | `<hgroup></hgroup>` | :heavy_check_mark: |
| `Hr` | `<hr />` | :x: |
| `Html` | `<html></html>` | :heavy_check_mark: |
| `I` | `<i></i>` | :heavy_check_mark: |
| `Iframe` | `<iframe></iframe>` | :heavy_check_mark: |
| `Img` | `<img />` | :x: |
| `Input` | `<input />` | :x: |
| `Ins` | `<ins></ins>` | :heavy_check_mark: |
| `Isindex` | `<isindex></isindex>` | :heavy_check_mark: |
| `Kbd` | `<kbd></kbd>` | :heavy_check_mark: |
| `Keygen` | `<keygen></keygen>` | :heavy_check_mark: |
| `Label` | `<label></label>` | :heavy_check_mark: |
| `Legend` | `<legend></legend>` | :heavy_check_mark: |
| `Li` | `<li></li>` | :heavy_check_mark: |
| `Link` | `<link />` | :x: |
| `Map` | `<map></map>` | :heavy_check_mark: |
| `Mark` | `<mark></mark>` | :heavy_check_mark: |
| `Menu` | `<menu></menu>` | :heavy_check_mark: |
| `Meta` | `<meta />` | :x: |
| `Meter` | `<meter></meter>` | :heavy_check_mark: |
| `Nav` | `<nav></nav>` | :heavy_check_mark: |
| `Noframes` | `<noframes></noframes>` | :heavy_check_mark: |
| `Noscript` | `<noscript></noscript>` | :heavy_check_mark: |
| `Object` | `<object></object>` | :heavy_check_mark: |
| `Ol` | `<ol></ol>` | :heavy_check_mark: |
| `Optgroup` | `<optgroup></optgroup>` | :heavy_check_mark: |
| `Option` | `<option></option>` | :heavy_check_mark: |
| `Output` | `<output></output>` | :heavy_check_mark: |
| `P` | `<p></p>` | :heavy_check_mark: |
| `Param` | `<param></param>` | :heavy_check_mark: |
| `Pre` | `<pre></pre>` | :heavy_check_mark: |
| `Progress` | `<progress></progress>` | :heavy_check_mark: |
| `Q` | `<q></q>` | :heavy_check_mark: |
| `Rp` | `<rp></rp>` | :heavy_check_mark: |
| `Rt` | `<rt></rt>` | :heavy_check_mark: |
| `Ruby` | `<ruby></ruby>` | :heavy_check_mark: |
| `S` | `<s></s>` | :heavy_check_mark: |
| `Samp` | `<samp></samp>` | :heavy_check_mark: |
| `Script` | `<script></script>` | :heavy_check_mark: |
| `Section` | `<section></section>` | :heavy_check_mark: |
| `Select` | `<select></select>` | :heavy_check_mark: |
| `Small` | `<small></small>` | :heavy_check_mark: |
| `Source` | `<source></source>` | :heavy_check_mark: |
| `Span` | `<span></span>` | :heavy_check_mark: |
| `Strike` | `<strike></strike>` | :heavy_check_mark: |
| `Strong` | `<strong></strong>` | :heavy_check_mark: |
| `Style` | `<style></style>` | :heavy_check_mark: |
| `Sub` | `<sub></sub>` | :heavy_check_mark: |
| `Sup` | `<sup></sup>` | :heavy_check_mark: |
| `Table` | `<table></table>` | :heavy_check_mark: |
| `Tbody` | `<tbody></tbody>` | :heavy_check_mark: |
| `Td` | `<td></td>` | :heavy_check_mark: |
| `Textarea` | `<textarea></textarea>` | :heavy_check_mark: |
| `Tfoot` | `<tfoot></tfoot>` | :heavy_check_mark: |
| `Th` | `<th></th>` | :heavy_check_mark: |
| `Thead` | `<thead></thead>` | :heavy_check_mark: |
| `Time` | `<time></time>` | :heavy_check_mark: |
| `Title` | `<title></title>` | :heavy_check_mark: |
| `Tr` | `<tr></tr>` | :heavy_check_mark: |
| `Track` | `<track></track>` | :heavy_check_mark: |
| `Tt` | `<tt></tt>` | :heavy_check_mark: |
| `U` | `<u></u>` | :heavy_check_mark: |
| `Ul` | `<ul></ul>` | :heavy_check_mark: |
| `Variable` | `<variable></variable>` | :heavy_check_mark: |
| `Video` | `<video></video>` | :heavy_check_mark: |
| `Wbr` | `<wbr></wbr>` | :heavy_check_mark: |