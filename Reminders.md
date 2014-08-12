# HTML

## Document Outline
- Sectioning Content: (adds to the DO)
  - `section`
  - `aside`
  - `nav`
  - `article`
- Sectioning Roots: (outlines are encapsulated, hidden from the DO)
  - `body`
  - `figure`
  - `blockquote`
  - `td`
  - `fieldset`
  - `details`
  - `dialog`
- The `li` Element seems like it should be a Sectioning Root but it is not! Do not contain sectioning content inside an `li` unless you want to change the DO!
- Two guidelines for using `aside`:
  - The normal flow of the document must not be disturbed if the aside were removed, so the reader should be able to completely skip it without missing a beat.
  - The aside itself must make sense isolated and out of context, so reading the aside all by itself should make sense.
- `header` vs. `footer`: a fine line
  - `header` should contain introductory content, data about *the section itself*, such as headings, a table of contents, a list of authors/editors, time written/published/updated, and related tags.
  - `footer` should contain secondary information, data about *the content in the section*, such as copyright information, contact information, related links or references, and footnotes.

## Links
- The text content inside `a` Elements should be more verbose (for SEO). Use the `title` attribute for a description of the linked document.
- Given an Element, when deciding to add a link to that element, always put the link *inside* the other element. E.g. always do `code > a` or `dfn > a`, not `a > code` or `a > dfn`.

## Other
- Use `h* > span` for subheadings, not `small`.
- Use `b` explicitly for keywords/technical terms *only*.
- Use `i` explicitly for proper nouns/common phrases *only*.
- Don't use `<hr/>` at all. Use `...</section><section>...` instead.
- `img[alt]` attributes should be descriptive.
- [Lists](https://github.com/chharvey/chharvey.github.io/wiki/Lists)
- Every `dfn` Element must have an `[id]` attribute. Thus there must only be one `dfn` per page that contains a given term in question. Furthermore, other hyperlinks can point to the defining instance of the term.

# CSS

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

## Selectors

See the [Selectors Level 3](http://www.w3.org/TR/css3-selectors/#selectors) recommendation for more details.

### Individual Selectors

selector | element(s) selected | specificity
-------- | ------------------- | -----------
`foo {}` | element(s) whose tag name is exactly `foo` | 1
`#foo {}` | element whose `id` attribute is exactly `foo`. This selects the same as `[id="foo"] {}` but it is higher in specificity | 1-0-0
`.foo {}` | element(s) whose `class` attribute is exactly `foo`. This is equivalent to `[class="foo"] {}` | 1-0
`[bar] {}` | element(s) that have a `title` attribute | 1-0
`[bar="foo"] {}` | element(s) whose `bar` attribute is exactly `foo` | 1-0
`[bar*="foo"] {}` | element(s) whose `bar` attribute contains the substring `foo` | 1-0
`[bar^="foo"] {}` | element(s) whose `bar` attribute begins with the substring `foo` | 1-0
`[bar$="foo"] {}` | element(s) whose `bar` attribute ends with the substring `foo` | 1-0
`[bar~="foo"] {}` | element(s) whose `bar` attribute contains a space-separated list of values, one of which is exactly `foo`. This is equivalent to `[bar="foo"], [bar^="foo "], [bar*=" foo "], [bar$=" foo"] {}` | 1-0

### Combinators

selector | element(s) selected | specificity
-------- | ------------------- | -----------
`‹foo›‹bar› {}` | element(s) that match `‹foo›` *and* `‹bar›`. Examples: `#foo.bar {}`, `.foo.bar {}`, `.foo[baz="bar"] {}` | add each component (e.g. 1-0 + 1-0 = 2-0)
`‹foo›, ‹bar› {}` | element(s) that match either selector (or both) | specificity of either selector (whichever applies). If both apply, take the higher one
`‹foo› + ‹bar› {}` | any `‹bar›` sibling immediately following `‹foo›` (This is *not* "the first `‹bar›` sibling following `‹foo›`". For that, you would have to use `‹foo› ~ ‹bar›:first-of-type {}`) | add each component
`‹foo› ~ ‹bar› {}` | any `‹bar›` sibling, if it exists, following `‹foo›` (including adjacent sibling if it exists) | add each component
`‹foo› > ‹bar› {}` | any `‹bar›` child of `‹foo›` | add each component
`‹foo› ‹bar› {}` | any `‹bar›` descendant of `‹foo›` (including child if it exists) | add each component
