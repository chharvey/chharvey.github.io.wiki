# HTML

## Document Outline
- Two guidelines for using `aside`:
  - The normal flow of the document must not be disturbed if the aside were removed, so the reader should be able to completely skip it without missing a beat.
  - The aside itself must make sense isolated and out of context, so reading the aside all by itself should make sense.
- `header` vs. `footer`: a fine line
  - `header` should contain introductory content, data about *the section itself*, such as headings, a table of contents, a list of authors/editors, time written/published/updated, and related tags.
  - `footer` should contain secondary information, data about *the content in the section*, such as copyright information, contact information, related links or references, and footnotes.

## Links
- The text content inside `a` Elements should be more verbose (for SEO). Use the `title` attribute for a description of the linked document.
- Given an Element, when deciding to add a link to that element, always put the link *inside* the other element. E.g. always do `code > a` or `dfn > a`, not `a > code` or `a > dfn`.

## Stressed Text
The following examples illustrate how the placement of the <code>em</code> Element changes the meaning of the statement.

    Are you <em>really</em> going to buy these jeans?
        (or are you just saying you will?)
    Are you really going to buy <em>these</em> jeans?
        (or wouldn’t you like those jeans better?)
    Are you really going to <em>buy</em> these jeans?
        (or are you going to steal them?)
    Are <em>you</em> really going to buy these jeans?
        (or am I going to have to buy them for you?)

## Forms
- Radio buttons with the same `[name]` attribute value are in the same **radio button group**&mdash;only one radio button in a radio button group may be selected.

## Boolean Attributes

In HTML4, the blatant presence of a boolean attribute implied it was true, and the absence of the attribute implied it was false. This blanket rule led to many confusing loopholes, such as setting the attribute's value to a nonstandard string or boolean keyword. With `[checked="false"]` for example, the Element's `[checked]` attribute would be rendered as true. This is because the attribute was present, despite its value being `"false"`.

In HTML5, there are exactly three valid ways to mark up an Element with a boolean attribute as true: you must include the attribute either as shorthand form (without a value), or with exactly one of two values: the empty string, or a string matching the attribute's name. There is exactly one valid way to mark up the attribute as false: simply do not include it in the opening tag. The examples below are all valid HTML5 and are semantically equivalent. In addition, the last two examples are valid XML.

    <div itemscope> This is valid HTML but invalid XML! </div>
    <div itemscope=""> This is valid HTML and also valid XML. </div>
    <div itemscope="itemscope"> This is also valid HTML and XML, but a bit verbose. </div>

**The following examples are *incorrect and invalid* ways to use a boolean attribute.**

    <div itemscope="true"> This is invalid! </div>
    <div itemscope="false"> This is invalid and misleading! </div>
    <div itemscope="1"> This is also invalid! </div>
    <div itemscope="0"> This is also invalid! </div>
    <div itemscope="any-other-nonempty-string"> This is also invalid! </div>

## Enumerated Attributes

Enumerated attributes are attributes whose values must be chosen from a pre-defined set. An example would be `[data-status]`: its value must be exactly one of `"draft"`, `"complete"`, or `"released"`.

It is important to differentiate between Boolean attributes and Enumerated attributes. While the mere *existence* of a boolean attribute implies its value (which is true), an Enumerated attribute must have a value set, and this value must be from a set of pre-determined values (most likely not the empty string or the same name as the attribute itself).

An example of such a confusing case is the `[contenteditable]` enumerated attribute. Two allowed values of this attribute are `"true"` and `"false"`. When `[contenteditable="true"]`, the meaning is clear: the element is editable by the user. And when `[contenteditable="false"]`, the element does not allow editing even though the attribute is present. If this were a boolean attribute, the element *would* allow editing either way. When `[contenteditable]` is missing, the editable behavior is inherited by its parent element, so it may still be editable even with the attribute missing.

# CSS

## Table of Special Characters in CSS

character | official use | official use in attribute selector | unofficial use
--------- | ------------ | ---------------------------------- | --------------
`~` | sibling combinator | space-separated value | ---
`!` | `!important` | none | *may be reserved for force selector (CSS4)*
`@` | media queries, **Less** variables | none | ---
`#` | id selector | none | ---
`$` | **Sass** variables | ends with | ---
`%` | **Sass** silent class | none | *proposal for `itemtype` selector*
`^` | none | starts with | ---
`&` | **Less** "ditto" | none | ---
`*` | universal selector | contains | ---
`-` | browser vendor prefix | none | ---
`_` | none | none | class prefix for hacks
`+` | next sibling combinator | none | ---
`.` | class selector | none | ---
`>` | child selector | none | ---
`<` | none | none | *may be reserved for parent selector (CSS4)*
`:` | pseudo-class | none | ---
`::` | pseudo-element | none | ---
`?` | none | none | *proposal for `itemprop` selector*
`/` | divide operation in **Less**/**Sass** | none | ---
`|` | none? | starts with or contains, followed by hyphen | ---

## Position

`static` (default)
: the element is positioned according to the normal flow of the page

`relative`
: the element is adjusted from its normal static position. no other elements are affected (a space is left where this element would have been)

`absolute`
: the element is positioned relative to its **nearest ancestor that has a non-static `position`**
: usually a hack will involve setting a parent element's `position: relative;` but not making any adjustments to the parent. This way, a child will be positioned relative to its parent rather than the `body`.

`fixed`
: the element is positioned according to the window. scrolling, etc. does not affect its position

## Font Properties
```
font: [ ‹font-style› ]? [ ‹font-variant› ]? [ ‹font-weight› ]? ‹font-size› [ /‹line-height› ]? ‹font-family›
```
OR:
```
font: caption | icon | menu | message-box | small-caption | status-bar
```

## Selectors

See the [Selectors Level 3](http://www.w3.org/TR/css3-selectors/#selectors) and [Selectors Level 4](https://www.w3.org/TR/selectors4/#structure) recommendations for more details.

### Simple Selectors

selector | element(s) selected | specificity
-------- | ------------------- | -----------
`foo {}` | element(s) whose tag name is exactly `foo` | 1
`#foo {}` | element whose `id` attribute is exactly `foo`. This selects the same as `[id="foo"] {}` but it is higher in specificity | 1-0-0
`.foo {}` | element(s) whose `class` attribute contains a `foo` token. This is equivalent to `[class~="foo"] {}` | 1-0
`[bar] {}` | element(s) that have a `bar` attribute | 1-0
`[bar="foo"] {}` | element(s) whose `bar` attribute value is exactly `foo` | 1-0
`[bar*="foo"] {}` | element(s) whose `bar` attribute value contains the substring `foo` | 1-0
`[bar^="foo"] {}` | element(s) whose `bar` attribute value begins with the substring `foo` | 1-0
`[bar$="foo"] {}` | element(s) whose `bar` attribute value ends with the substring `foo` | 1-0
`[bar~="foo"] {}` | element(s) whose `bar` attribute value contains a space-separated list of values, one of which is exactly `foo`. This is equivalent to `[bar="foo"], [bar^="foo "], [bar*=" foo "], [bar$=" foo"] {}` | 1-0
`[bar|="foo"] {}` | element(s) whose `bar` attribute value is exactly `foo` or begins with the substring `foo-`. This is equivalent to `[bar="foo"], [bar^="foo-"] {}` | 1-0

### Compound (Qualified) Selectors
selector | element(s) selected | specificity
-------- | ------------------- | -----------
`‹foo›‹bar› {}` | element(s) that match both simple selectors `‹foo›` *and* `‹bar›`. Examples: `#foo.bar {}`, `.foo.bar {}`, `.foo[baz="bar"] {}` | add each component (e.g. 1-0 + 1-0 = 2-0)

### Complex Selectors (Selectors with Combinators)

selector | element(s) selected | specificity
-------- | ------------------- | -----------
`‹foo› + ‹bar› {}` | any `‹bar›` sibling immediately following `‹foo›` (This is *not* "the first `‹bar›` sibling following `‹foo›`". For that, you would have to use `‹foo› ~ ‹bar›:first-of-type {}`) | add each component
`‹foo› ~ ‹bar› {}` | any `‹bar›` sibling, if it exists, following `‹foo›` (including adjacent sibling if it exists) | add each component
`‹foo› > ‹bar› {}` | any `‹bar›` child of `‹foo›` | add each component
`‹foo› ‹bar› {}` | any `‹bar›` descendant of `‹foo›` (including child if it exists) | add each component

### Selector Lists
selector | element(s) selected | specificity
-------- | ------------------- | -----------
`‹foo›, ‹bar› {}` | element(s) that match either selector (or both) | specificity of either selector (whichever applies). If both apply, take the higher one


### Negation Selectors

selector | element(s) selected | logical operator | e.g. what will get selected
-------- | ------------------- | ---------------- | ---------------------------
`a {}`                 | `a` elements | | `a` only
`.B {}`                | elements classed `.B` | | `div.B`
`a, .B {}`             | `a` elements, along with elements classed `.B` | "OR" | `a`, `div.B`, `a.B`
`a.B {}`               | `a` elements classed `.B` | "AND" | `a.B` only
`:not(a) {}`           | elements that are not `a` elements | "NOT" | `div.B`
`:not(.B) {}`          | elements that are not classed `.B` | "NOT" | `a.C`
`:not(a), :not(.B) {}` | elements that are not `a` elements, along with elements that are not classed `.B` | "NAND" | `a.C`, `div.B`
`:not(a.B) {}`         | elements that are not `a` elements classed `.B` (logically the same as `:not(a), :not(.B) {}`, but **is not syntactically valid CSS**) | "NAND" | `a.C`, `div.B`
`:not(a):not(.B) {}`   | elements that are not `a` elements and that are not classed `.B` | "NOR" | `div.C`
`:not(a, .B) {}`       | the complement of the set of elements consisting of `a` elements along with elements classed `.B` (logically the same as `:not(a):not(.B) {}`, but **is not syntactically valid CSS**) | "NOR" | `div.C`

### Selector Order

Within a stylesheet, the order of selectors is not that crucial (assuming, of course, that your stylesheets are organized properly). Stylesheets should be modular, containing similar classes for similar functions. Thus the problem of organizing your selectors really becomes organizing your stylesheets. However, even within similar selectors, there are some cases in which ordering is important. Consider the example below.

```html
<style>
.foo + .bar {color: red;}  /* if .bar immediately follows .foo, it is colored red */
.foo ~ .bar {color: blue;} /* all .bar following .foo are colored blue */
</style>
<div class="foo"> Exercise: </div>
<div class="bar"> What color is this? Hint: it's not red. </div>
```

The adjacent sibling of an element *is* a general sibling, but it is a &ldquo;specific&rdquo; type of sibling, namely, an adjacent one. Therefore it's a common misconception that the selector `.foo + .bar {}` has a higher **specificity** than `.foo ~ .bar {}`, and thus the former will override the latter (regardless of the order in which they are defined). After all, wouldn't you think that a `.foo + .bar {}` is a special case of `.foo ~ .bar {}`? Actually, these two selectors actually have equivalent **specificity**, so whichever one is written last in the stylesheet will take precedence. The `div.bar` in the exercise above is blue.

The bottom line is that authors must define `.foo ~ .bar {}` *before* `.foo + .bar {}` in the stylesheet in order to get the results they expect. The same method applies to `.baz .qux {}` and `.baz > .qux {}`: the former must be defined before the latter because the latter is a special case of the former, even though they have the same specificity.

# Miscellaneous Tidbits

Browsers will automatically change the glyphs for the css `quotes` property of the `q` element depending on the `html[lang]` attribute. If `html[lang="en"]` then it will set `q { quotes: '“' '”'; }`, but if for example `html[lang="fr"]` then it will set `q { quotes: '«' '»'; }`. The more you know!
