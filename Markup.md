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
* <p><u><b><sup>some</sup></b><i><sub>mixed</sub></i><b><i>text</i></b></u></p>
  * ```__**^^some^^**//,,mixed,,//**//text//**__```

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