# General
- Spaces refer to the character [U+0020](http://www.fileformat.info/info/unicode/char/0020/index.htm)
- Use 1 tab [U+0009](http://www.fileformat.info/info/unicode/char/0009/index.htm) for each level of indent.
- Tab size is 4 by default, but authors may change it to match workplace convention.

# HTML
- Apostrophes (`'`) should be right single quotes `&rsquo;` on important pages such as main home pages, technical documents, blog posts, etc. *? On regular pages ?, don't worry about it. The typographical precision is not worth the effort.*
- All self-closing tags should end in `/>`, not ` `` />` (no space before slash). And always use closing tags (XHTML format).

# CSS

## Property Formatting

- Each property (style declaration) inside a block must be indented by 1 tab, plus optional additional spaces to vertically align vendor-specific prefixes.
- The colon (`:` [U+003A](http://www.fileformat.info/info/unicode/char/003a/index.htm)) between the property name and value must not be preceded by any spaces, but must be followed by at least one space. Add spaces to vertically align similar property values.
- Each value, including the last in the block, must be followed by a semicolon (`;` [U+003B](http://www.fileformat.info/info/unicode/char/003b/index.htm))

Example:

    .selector {
        padding: 0;
        margin:  0;
        -webkit-transform: translate(100px) rotate(20deg);
           -moz-transform: translate(100px) rotate(20deg);
                transform: translate(100px) rotate(20deg);
    }

## Selector Formatting

- Each selector must appear on its own line, except in the case of combination selectors (child, descendant, sibling, etc.).
- The opening brace of the block (`{` [U+007B](http://www.fileformat.info/info/unicode/char/007b/index.htm) must follow the last selector after one space, on the same line. The closing brace (`}` [U+007D](http://www.fileformat.info/info/unicode/char/007d/index.htm)) must be on its own line after the declarations in the block.
- One exception to these selector rules is for similar selectors in, for example, a reset stylesheet. Another exception is if multiple style blocks in succession each contain one declaration or multiple parallel declarations.

Example:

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
