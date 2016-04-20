DragonCreole is a text format that is converted to HTML, using special formatting marks to determine the formatting of the resulting HTML.

### Basic Formatting

* **Bold Text** is created by surrounding text in double-asterisks:
  * ```**Bold Text**```
* *Italic Text* is created by surrounding text in double forward-slashes:
  * ```//Italic Text//```
* <u>Underlined Text</u> is created by surrounding text in double underscores:
  * ```__Underlined Text__```
* <sup>Super-Script Text</sup> is created by surrounding text with double chevrons:
  * ```^^Super-Script Text^^```
* <sub>Sub-Script Text</sub> is created by surrounding text with double commas:
  * ```,,Sub-Script Text,,```
* <del>Strike-Through Text</del> is created by surrounding text with double hyphens:
  * ```--Strike-Through Text--```
* <p><u><b><sup>some</sup></b><i><sub>mixed</sub></i><del>up</del><b><i>text</i></b></u></p>
  * ```__**^^some^^**//,,mixed,,//**//text//**__```

### Paragraphs
Paragraphs are automatically created by putting in ordinary line breaks.  However, by placing special markers at the front of a paragraph, you can change how it is rendered.

|Marking|Effect
|---:|:---
|```><```|Aligns the paragraph to the left (default)
|```>_```|Aligns the paragraph to the center
|```>>```|Aligns the paragraph to the right
|```>=```|Gives the paragraph justified alignment

Alternatively, the > mark in the front can be replaced by a : mark.  Doing so will indent the paragraph.  Using more than one : mark will increase the amount of indentation.

### Links
Links are created by surrounding the link URL in doubled square-brackets:

```A link to [[https://github.com]]```

Alternate text can be displayed in place of the URL by placing a pipe character at the end of the URL, and then entering the label text after that:

```A link to [[https://github.com|Github]]```

### Images
Images are created by surrounding the image filename with double curly-brackets:

```{{StarryNight.jpeg}}```

Images can also be given parameters:

```
{{StarryNight.jpeg|Starry Night;w=150;h=125;c=boxedImage}}
{{Image_Name.ext|Alternate Text;w=width;h=height;c=css_class}}
```

### Lists
WikiCreole supports unordered bullet lists, along with three types of ordered lists: numbered, alphabetical, and roman numerals.

Starting a line with an asterisk and then a period will create an unordered bullet list.  Adding more asterisks will allow you to indent the list and create sub-lists:

This:
```
* A bullet list
* Item 2
** Sub-Item 1
*** Sub-Sub-Item 1
* Item 3
```

Becomes this:
<ul>
<li>A bullet list</li>
<li>Item 2
<ul>
<li>Sub-Item 1
<ul>
<li>Sub-Sub-Item 1</li>
</ul>
</ul>
<li>Item 3</li></ul>


For ordered lists, you use different characters instead of the asterisk.  For numbered lists, you use the # sign.  For alphabetical lists, you use the @ character.  For roman numeral lists, you use the ! character.  You can even mix and match different list types within the same list.

So, take this little mess of sub-lists:
```
* A bullet list with mixed sub-lists
* Item 2
## Sub-Item 1
*** Sub-Sub-Item 1
*** Sub-Sub-Item 2
## Sub-Item 2
@@@ Sub-Sub-Item 3
@@@ Sub-Sub-Item 4
## Sub-Item 3
!!! Sub-Sub-Item 5
!!! Sub-Sub-Item 6
* Item 3
```

And you get this (not really, github's CSS screws with it):
<ul>
<li>A bullet list with mixed sub-lists</li>
<li>Item 2
<ol>
<li>Sub-Item 1
<ul>
<li>Sub-Sub-Item 1</li>
<li>Sub-Sub-Item 2</li>

</ul>
<li>Sub-Item 2
<ol type='A'>
<li>Sub-Sub-Item 3</li>
<li>Sub-Sub-Item 4</li>

</ol>
<li>Sub-Item 3
<ol type='I'>
<li>Sub-Sub-Item 5</li>
<li>Sub-Sub-Item 6</li>

</ol>
</ol>
<li>Item 3</li></ul>

### Definition Lists
In addition to ordered and unordered lists, WikiCreole also supports definitions lists.

This markup is used for definition lists:
```
; Term 1
: Definition 1 goes here
; Term 2
: Definition 2 goes here
```

Which becomes the following:
<dl>
<dt>Term 1</dt>
<dd>Definition 1 goes here</dd>
<dt>Term 2</dt>
<dd>Definition 2 goes here</dd>
</dl>

### Tables
Like Creole, WikiCreole supports tables via the pipe character.  So, text like this:
```
|=1|=a
|2|b
|3|c
```
Becomes this:<table>
  <tr>
    <th>1</th>
    <th>a</th>
  </tr>
  <tr>
    <td>2</td>
    <td>b</td>
  </tr>
  <tr>
    <td>3</td>
    <td>c</td>
  </tr>
</table>

Unlike Creole however, you can make table cells span across multiple columns by placing one or more + signs at the front of the cell, like so:
```
|=|=the|=table|=header
|a|single|table|row
|b|single|table|row
|c|+double-wide|row
|d|++triple-wide row
|+++quadruple-wide row
```

Which in turn becomes:
<table>
  <tr>
    <th></th>
    <th>the</th>
    <th>table</th>
    <th>header</th>
  </tr>
  <tr>
    <td>a</td>
    <td>single</td>
    <td>table</td>
    <td>row</td>
  </tr>
  <tr>
    <td>b</td>
    <td>single</td>
    <td>table</td>
    <td>row</td>
  </tr>
  <tr>
    <td>c</td>
    <td colspan='2'>double-wide</td>
    <td>row</td>
  </tr>
  <tr>
    <td>d</td>
    <td colspan='3'>triple-wide row</td>
  </tr>
  <tr>
    <td colspan='4'>quadruple-wide row</td>
  </tr>
</table>

### Preformatted Text
Like Creole, DragonCreole supports preformatting text, which is unaffected by the parser and returned verbatim.

So, input such as this:
```
{{{
**bold text**
//italic text//
__underlined text__
^^super-script text^^
,,sub-script text,,
__**^^some^^**//,,mixed,,//--up--**//text//**__
}}}
```

Simply becomes this:
```
**bold text**
//italic text//
__underlined text__
^^super-script text^^
,,sub-script text,,
__**^^some^^**//,,mixed,,//--up--**//text//**__
```

### Headings
Headings are created by placing one or more equal signs at the beginning of a line.  Up to six heading levels are supported.

So, writing this:
```
= Heading 1
== Heading 2
=== Heading 3
==== Heading 4
===== Heading 5
====== Heading 6
```

Will turn into this:
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6