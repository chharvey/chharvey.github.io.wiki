# General

- Spaces refer to the character [U+0020](http://www.fileformat.info/info/unicode/char/0020/index.htm)
- Use 2 spaces (*not a tab* [U+0009](http://www.fileformat.info/info/unicode/char/0009/index.htm)) for each level of indent. If using tabs in your text editor, use soft tabs that expand to 2 spaces.
- When writing prose, line break violations:
  - right after a preposition (to, for, with, over, by, etc.)
  - after a 2- or 3-letter word
  - in the middle of a highlighted phrase (`em`, `strong`, etc.) 3 words or fewer
- When writing prose on important/formal pages such as landing pages, technical documents, blog posts, etc., (*On informal pages, don't worry about it. The typographical precision is not worth the effort.*):
  - Use right&rsquo; single&rsquo; quote&rsquo; (`&rsquo;` [U+2019](http://www.fileformat.info/info/unicode/char/2019/index.htm)) instead of apostrophe' ([U+0027](http://www.fileformat.info/info/unicode/char/0027/index.htm)) for contractions.
  - Use &ldquo;left/right double quotation marks&rdquo; (`&ldquo; &rdquo;` [U+201C](http://www.fileformat.info/info/unicode/char/201c/index.htm) [U+201D](http://www.fileformat.info/info/unicode/char/201d/index.htm)) instead of "normal quotation marks" (`&quot;` [U+0022](http://www.fileformat.info/info/unicode/char/0022/index.htm))

# HTML

- Use valid XML:
  - Always close tags. `<p></p>`, `<li></li>`
  - Always close self-closing tags with a slash, but no space before slash. E.g.: `<br/>`, `<hr/>`, `<img/>`, `<input/>`.
  - Always surround attribute values with double-quotes ([U+0022](http://www.fileformat.info/info/unicode/char/0022/index.htm)): `class="my-class"`
  - Always use empty string for value of [boolean attributes](https://github.com/chharvey/chharvey.github.io/wiki/Reminders#boolean-attributes): `checked=""`.

## Optimization

- In a `<table>`, insert the `<caption>`, `<thead>`, and `<tfoot>` *before* the main table content.

# CSS

## Property Formatting

- Indent each property by 2 spaces, plus optional spaces for vertical alignment.
- Omit space before, but insert space(s) after `:` in each property declaration.
- End each property declaration (including last) with `;`.

```css
.selector {
  padding: 0;
  margin:  0;
  -webkit-transform: translate(100px) rotate(20deg);
     -moz-transform: translate(100px) rotate(20deg);
          transform: translate(100px) rotate(20deg);
}
```

## Selector Formatting

- Put each selector on its own line, except for combination selectors (child, descendant, sibling, etc.).
- Put the `{` for the rule declaration on the same line as the last selector, followed by a space.
- Put the `}` on its own line after the rule declaration.
- Exceptions:
  - reset stylesheet, where very many selectors are used for one rule declaration
  - many rule declarations with similar or parallel property declarations
  - when entire rule declaration is on one line, *do not* insert spaces immediately inside the `{` and `}` (like you would do in JS)

```css
section, article, aside, nav,
main, header, footer,
h1, h2, h3, h4, h5, h6 {
    padding: 0;
    margin:  0;
}
.cell-1o1 {display: table-cell; width: 100%;}
.cell-1o2 {display: table-cell; width:  50%;}
.cell-1o3 {display: table-cell; width:  33.333%;}
.cell-1o4 {display: table-cell; width:  25%;}
.cell-1o5 {display: table-cell; width:  20%;}
.cell-1o6 {display: table-cell; width:  16.667%;}
```

## Stylesheet Anatomy

### Filename

- Include at the top of every Less stylesheet *after* imports and other such directives.
- Indent filename with 4 spaces.
- Lines above and below the filename contain `#` signs, extending 2 to the left and 2 to the right of the filename.
- Surround line above with `/*` and `*\`
- Surround line below with `\*` and `*/`

Notice the line above ends with, and bottom line begins with, a *backslash* (`\`, not forward slash `/`). Thus all 3 lines are the same comment and the filename gets included in the comment. Use block comment notation so that it gets compiled into the CSS files (if you wish).

```js
/*#############*\
    grid.less
\*#############*/
```

If you don't want the filename compiled into the output CSS, use inline comments:

```js
//#############//
//  grid.less  //
//#############//
```

### Table of Contents

- After the filename and preceded by a blank line
- Use inline comments for all headings `//`
- Each heading in TOC preceded by a hyphen (per Markdown `li`)
- Keep it simple. Use only 2 levels of headings: top-level and low-level (like `h1` and `h2`). If you need deeper levels, break up the file into smaller stylesheets.
- `Table Of Contents` Are In Title Case
- TOP-LEVEL HEADINGS ARE IN ALL CAPS
- Low-level headings are First cap only (Sentence case), indented by 2 spaces

```js
//Table Of Contents
//- HORIZONTAL GRID
//  - Widths
//  - Lines and units
//  - Automated box widths
//  - Undo golden widths and margins
//- VERTICAL GRID
//  - Font size and line height
//  - Padding, margin, border
```

### Group Headings

Group headings are titles of sections within a stylesheet.
- all headings preceded by `#` sign (for easy search-and-replace)
- all headings are block comments enclosed in `/*` and `*/` (if you wish, otherwise use inline)
- all headings are also enclosed in 2 spaces on each side
- lines before and after headings are inline comments (*not* block comments), enclosed in `//` and `//`
- footing at end of section is inline comment starting with `#end` (for easy find-and-replace)

#### Top-Level Headings

- preceded by 2 blank lines
- ALL CAPS
- lines before and after contain `+` signs, extending 2 in and 2 out to heading name

```js
//++++++++++++++++++++//
/*  #HORIZONTAL GRID  */
//++++++++++++++++++++//
```

If you don't want the top-level heading compiled into the output CSS, use inline comments:

```js
//++++++++++++++++++++//
//  #HORIZONTAL GRID  //
//++++++++++++++++++++//
```

At the end of the top-level section, include the following inline comment:

```js
//++++ #end HORIZONTAL GRID ++++//
```

- ALL CAPS
- four surrounding `+` signs

#### Low-Level Headings

- preceded by 1 blank line
- First cap only (Sentence case)
- lines before and after contain `-` signs, extending out to heading name

```js
//--------------------//
/*  #Lines and units  */
//--------------------//
```

If you don't want the low-level heading compiled into the output CSS, use inline comments:

```js
//--------------------//
//  #Lines and units  //
//--------------------//
```

At the end of the low-level section, include the following inline comment:

```js
//---- #end Lines and units ----//
```

- First cap only (Sentence case)
- four surrounding `-` signs
