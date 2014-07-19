Stylesheets should be imported in order from most generic to least generic. It is recommended to split stylesheets into the following categories. Notice the categories go from general to specific, like an *inverted pyramid*.

1. global settings (site-wide, math functions, number and color constants)
-  reset (element selectors only)
-  layout and containers (grids, etc.)
-  tools and mixins (css helpers)
-  components (parts that build Objects)
-  typographical Objects (body copy, headings, paragraphs, text-level Elements, forms, etc.)
-  modules (non-text-based Objects)
-  style trumps (states, anomalies, special cases, `!important`, etc.)

Each of these categories are described in further detail below.

# Settings

The Settings stylesheet contains all the variables, functions, and constants that you want accessible throughout the entire site. This file doesn't actually produce any CSS. Since it's imported first, every other CSS (or Less) file has access to it. Settings include&mdash;

- global variables that are used throught the site and give it its look and feel. Global variables such as the base font size, line height, font families, and base colors, provide the look-and-feel of the site and may be changed.
- math functions that encapsulate repetitive mathematical operations. These are *not* Mixins or Interfaces used for CSS; they are just helper functions.
- global constants such as numerical values, color values, etc.

# Reset

The Reset stylesheet removes the browser-default styles (e.g. margins, font styles, etc.) from all HTML Elements. Essentially, it strips the elements down to nothing. This is the first stylesheet with actual CSS. With the Reset put into place (and nothing else), every single Element would look exactly the same. The reset stylesheet is very broad and general, because it comes early in the Cascade and is likely to be overridden later.

The use of a CSS reset is controversial. Authors against the use of a reset would say there's no point in removing a margin if you're going to add it back in later; this is just more work for the browser. Proponents might say that there's no predicting how a browser might one day change the default presentation of an element (all of a sudden it might decide to just go ahead and italicize all paragraphs), so you might as well reset everything just in case.

# Layout

Layout stylesheets determine how and where Objects are placed on the page. These stylesheets will define only classes that are meant for *containers, not content*. Thus it is acceptable that these classes have presentational names (e.g., `left`).

However, it should be the responsibility of the CSS/HTML author to *not* use presentational names in the HTML source. It is recommended to use semantic classnames, e.g. `main`, and then either implement or include the layout (grid) classes. This way, if the design of the page were to change, all that would need to be changed is the CSS code.

# Tools

Tools are Mixins and Interfaces that, like functions, encapsulate repetitive tasks. These Interfaces are *not* meant to be added to Elements in the HTML source (that is, *Elements cannot instantiate Interfaces*). Rather, Interfaces are simply helper classes that repeat sets of CSS rules to achieve a function. These are likely to be implemented in higher-level Components and Objects.

The difference between functions (in the [settings](#settings) sheet) and tools is that functions simply return values, whereas tools return styles. For example, [the Less `lighten(@color)` function](http://lesscss.org/functions/#color-operations-lighten) takes a color as an input and returns another color as the output. On the other hand, a tool such as `.fontsize(@ratio)` is a Mixin that will take a ratio as an input and returns a set of CSS rules (e.g. `font-size: (@ratio * 16px); line-height: (1.5 / @ratio);`) as the output. Not all tools are Mixins. Some are regular classes, though they should still not be added to HTML Elements. These are called Interfaces. Think of them as Mixins with zero inputs. There is a reason they are not zero-parameter Mixins, which you can read about in *Object-Oriented CSS*.

# Components

Components are pieces of Objects that are used repetitively throughout the site. They utilize reusable and abstract design patterns, but do not describe whole Objects. An example would be a type of border used as a particular theme.

Like [tools](#tools), components should not be instantiated by HTML Elements. If an Element needs to "have" a certain component, it should instantiate an Object that implements that component's Interface. Read more about *Object-Oriented CSS* for details. Tools and components are very similar in that they group a particular set of styles to create design patterns. Technically, there is no real difference, but you can think of tools as **helpers for doing something** and components as **"Legos" for building Objects**. Tools typically have only one function (but may need more than one CSS rule to achieve it), while components typically add many features to an Object.

# Typography

Typographical Objects are mostly text-based and are used mainly in document prose. These include headings, paragraphs, block quotes, lists, figures, tables, and text-level semantics (highlighting, etc.). Some authors choose to split even these categories into separate sub-stylesheets.

This stylesheet does not use Element selectors as you would expect, but rather Objects that correspond to features of a document. For example, the Heading Object in this stylesheet will not have the selector `h1 {}`, but rather a class selector such as `.H {}`. *HTML elements on a page must instantiate the CSS Objects* for proper styling. Elements that do not instantiate an Object will be styled via [reset](#reset) or browser-default.

All of the stylesheets in the Typography category describe grouping content except for `_text.less`, which includes CSS for text-level content (phrasing content). The exception is `_code.less`, which, in addition to block-level code, contains CSS for the HTML `code` Element and also for inline-level spans of mathematical expressions.

Form Objects are typographical, though slightly less text-based, and are only used in forms. Examples include buttons, text boxes, drop-down lists, and check boxes.

# Modules

Modules are self-containing Objects that may be placed anywhere. They are not necessarily typographical or semantic (they might be instantiated by `div`s and `span`s), but their semantics are derived from their presentation. That is, the meaning of the Object can, for the most part, only be determined by how it looks. Examples include breadcrumb lists, warning labels, and word tags. More importantly, though, a module may not be semantic per se: it may have semantic sub-components (such as an image, heading, and paragraph) but the module as a whole is simply a grouping. A good example of this would be *the media object*.

# Trumps

...