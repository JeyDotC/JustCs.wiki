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
| `A` | `<a></a>` | Yes :heavy_check_mark: |
| `Abbr` | `<abbr></abbr>` | Yes :heavy_check_mark: |
| `Acronym` | `<acronym></acronym>` | Yes :heavy_check_mark: |
| `Address` | `<address></address>` | Yes :heavy_check_mark: |
| `Applet` | `<applet></applet>` | Yes :heavy_check_mark: |
| `Area` | `<area></area>` | Yes :heavy_check_mark: |
| `Article` | `<article></article>` | Yes :heavy_check_mark: |
| `Aside` | `<aside></aside>` | Yes :heavy_check_mark: |
| `Audio` | `<audio></audio>` | Yes :heavy_check_mark: |
| `B` | `<b></b>` | Yes :heavy_check_mark: |
| `Base` | `<base></base>` | Yes :heavy_check_mark: |
| `Basefont` | `<basefont></basefont>` | Yes :heavy_check_mark: |
| `Bb` | `<bb></bb>` | Yes :heavy_check_mark: |
| `Bdo` | `<bdo></bdo>` | Yes :heavy_check_mark: |
| `Big` | `<big></big>` | Yes :heavy_check_mark: |
| `Blockquote` | `<blockquote></blockquote>` | Yes :heavy_check_mark: |
| `Body` | `<body></body>` | Yes :heavy_check_mark: |
| `Br` | `<br />` | No :x: |
| `Button` | `<button></button>` | Yes :heavy_check_mark: |
| `Canvas` | `<canvas></canvas>` | Yes :heavy_check_mark: |
| `Caption` | `<caption></caption>` | Yes :heavy_check_mark: |
| `Center` | `<center></center>` | Yes :heavy_check_mark: |
| `Cite` | `<cite></cite>` | Yes :heavy_check_mark: |
| `Code` | `<code></code>` | Yes :heavy_check_mark: |
| `Col` | `<col></col>` | Yes :heavy_check_mark: |
| `Colgroup` | `<colgroup></colgroup>` | Yes :heavy_check_mark: |
| `Command` | `<command></command>` | Yes :heavy_check_mark: |
| `Datagrid` | `<datagrid></datagrid>` | Yes :heavy_check_mark: |
| `Datalist` | `<datalist></datalist>` | Yes :heavy_check_mark: |
| `Dd` | `<dd></dd>` | Yes :heavy_check_mark: |
| `Del` | `<del></del>` | Yes :heavy_check_mark: |
| `Details` | `<details></details>` | Yes :heavy_check_mark: |
| `Dfn` | `<dfn></dfn>` | Yes :heavy_check_mark: |
| `Dialog` | `<dialog></dialog>` | Yes :heavy_check_mark: |
| `Dir` | `<dir></dir>` | Yes :heavy_check_mark: |
| `Div` | `<div></div>` | Yes :heavy_check_mark: |
| `Dl` | `<dl></dl>` | Yes :heavy_check_mark: |
| `Dt` | `<dt></dt>` | Yes :heavy_check_mark: |
| `Em` | `<em></em>` | Yes :heavy_check_mark: |
| `Embed` | `<embed></embed>` | Yes :heavy_check_mark: |
| `Eventsource` | `<eventsource></eventsource>` | Yes :heavy_check_mark: |
| `Fieldset` | `<fieldset></fieldset>` | Yes :heavy_check_mark: |
| `Figcaption` | `<figcaption></figcaption>` | Yes :heavy_check_mark: |
| `Figure` | `<figure></figure>` | Yes :heavy_check_mark: |
| `Font` | `<font></font>` | Yes :heavy_check_mark: |
| `Footer` | `<footer></footer>` | Yes :heavy_check_mark: |
| `Form` | `<form></form>` | Yes :heavy_check_mark: |
| `Frame` | `<frame></frame>` | Yes :heavy_check_mark: |
| `Frameset` | `<frameset></frameset>` | Yes :heavy_check_mark: |
| `H1` | `<h1></h1>` | Yes :heavy_check_mark: |
| `H2` | `<h2></h2>` | Yes :heavy_check_mark: |
| `H3` | `<h3></h3>` | Yes :heavy_check_mark: |
| `H4` | `<h4></h4>` | Yes :heavy_check_mark: |
| `H5` | `<h5></h5>` | Yes :heavy_check_mark: |
| `H6` | `<h6></h6>` | Yes :heavy_check_mark: |
| `Head` | `<head></head>` | Yes :heavy_check_mark: |
| `Header` | `<header></header>` | Yes :heavy_check_mark: |
| `Hgroup` | `<hgroup></hgroup>` | Yes :heavy_check_mark: |
| `Hr` | `<hr />` | No :x: |
| `Html` | `<html></html>` | Yes :heavy_check_mark: |
| `I` | `<i></i>` | Yes :heavy_check_mark: |
| `Iframe` | `<iframe></iframe>` | Yes :heavy_check_mark: |
| `Img` | `<img />` | No :x: |
| `Input` | `<input />` | No :x: |
| `Ins` | `<ins></ins>` | Yes :heavy_check_mark: |
| `Isindex` | `<isindex></isindex>` | Yes :heavy_check_mark: |
| `Kbd` | `<kbd></kbd>` | Yes :heavy_check_mark: |
| `Keygen` | `<keygen></keygen>` | Yes :heavy_check_mark: |
| `Label` | `<label></label>` | Yes :heavy_check_mark: |
| `Legend` | `<legend></legend>` | Yes :heavy_check_mark: |
| `Li` | `<li></li>` | Yes :heavy_check_mark: |
| `Link` | `<link />` | No :x: |
| `Map` | `<map></map>` | Yes :heavy_check_mark: |
| `Mark` | `<mark></mark>` | Yes :heavy_check_mark: |
| `Menu` | `<menu></menu>` | Yes :heavy_check_mark: |
| `Meta` | `<meta />` | No :x: |
| `Meter` | `<meter></meter>` | Yes :heavy_check_mark: |
| `Nav` | `<nav></nav>` | Yes :heavy_check_mark: |
| `Noframes` | `<noframes></noframes>` | Yes :heavy_check_mark: |
| `Noscript` | `<noscript></noscript>` | Yes :heavy_check_mark: |
| `Object` | `<object></object>` | Yes :heavy_check_mark: |
| `Ol` | `<ol></ol>` | Yes :heavy_check_mark: |
| `Optgroup` | `<optgroup></optgroup>` | Yes :heavy_check_mark: |
| `Option` | `<option></option>` | Yes :heavy_check_mark: |
| `Output` | `<output></output>` | Yes :heavy_check_mark: |
| `P` | `<p></p>` | Yes :heavy_check_mark: |
| `Param` | `<param></param>` | Yes :heavy_check_mark: |
| `Pre` | `<pre></pre>` | Yes :heavy_check_mark: |
| `Progress` | `<progress></progress>` | Yes :heavy_check_mark: |
| `Q` | `<q></q>` | Yes :heavy_check_mark: |
| `Rp` | `<rp></rp>` | Yes :heavy_check_mark: |
| `Rt` | `<rt></rt>` | Yes :heavy_check_mark: |
| `Ruby` | `<ruby></ruby>` | Yes :heavy_check_mark: |
| `S` | `<s></s>` | Yes :heavy_check_mark: |
| `Samp` | `<samp></samp>` | Yes :heavy_check_mark: |
| `Script` | `<script></script>` | Yes :heavy_check_mark: |
| `Section` | `<section></section>` | Yes :heavy_check_mark: |
| `Select` | `<select></select>` | Yes :heavy_check_mark: |
| `Small` | `<small></small>` | Yes :heavy_check_mark: |
| `Source` | `<source></source>` | Yes :heavy_check_mark: |
| `Span` | `<span></span>` | Yes :heavy_check_mark: |
| `Strike` | `<strike></strike>` | Yes :heavy_check_mark: |
| `Strong` | `<strong></strong>` | Yes :heavy_check_mark: |
| `Style` | `<style></style>` | Yes :heavy_check_mark: |
| `Sub` | `<sub></sub>` | Yes :heavy_check_mark: |
| `Sup` | `<sup></sup>` | Yes :heavy_check_mark: |
| `Table` | `<table></table>` | Yes :heavy_check_mark: |
| `Tbody` | `<tbody></tbody>` | Yes :heavy_check_mark: |
| `Td` | `<td></td>` | Yes :heavy_check_mark: |
| `Textarea` | `<textarea></textarea>` | Yes :heavy_check_mark: |
| `Tfoot` | `<tfoot></tfoot>` | Yes :heavy_check_mark: |
| `Th` | `<th></th>` | Yes :heavy_check_mark: |
| `Thead` | `<thead></thead>` | Yes :heavy_check_mark: |
| `Time` | `<time></time>` | Yes :heavy_check_mark: |
| `Title` | `<title></title>` | Yes :heavy_check_mark: |
| `Tr` | `<tr></tr>` | Yes :heavy_check_mark: |
| `Track` | `<track></track>` | Yes :heavy_check_mark: |
| `Tt` | `<tt></tt>` | Yes :heavy_check_mark: |
| `U` | `<u></u>` | Yes :heavy_check_mark: |
| `Ul` | `<ul></ul>` | Yes :heavy_check_mark: |
| `Variable` | `<variable></variable>` | Yes :heavy_check_mark: |
| `Video` | `<video></video>` | Yes :heavy_check_mark: |
| `Wbr` | `<wbr></wbr>` | Yes :heavy_check_mark: |