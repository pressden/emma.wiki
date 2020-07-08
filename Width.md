There are a variety of `width` utility classes that offer more flexibility than the editor offers by default.

***

`alignnarrow`

Sets the max-width of an element to 580px.

By default, all elements have a max-width of 782px, and can be set to wide alignment (1100px) or full alignment (100%) using controls in the editor. However, on occasion a narrower max-width may be desired.

***

`w-fit-content`

This _reduces_ and element's width to fit its contents. Otherwise, the element will expand to its standard max-width. Without `w-fit-content`, borders and background colors of an element can be awkwardly wider than the element's contents.

In the examples below, the title text has a bottom border added to its container.

**Example without** `w-fit-content`

[[img/without-w-fit-content.jpg|height=200px]]

**Example with** `w-fit-content`

[[img/with-w-fit-content.jpg|height=200px]]