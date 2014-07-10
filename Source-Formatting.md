# General
- Spaces refer to the character [U+0020](http://www.fileformat.info/info/unicode/char/0020/index.htm)
- Use 1 tab [U+0009](http://www.fileformat.info/info/unicode/char/0009/index.htm) for each level of indent.
- Tab size is 4 by default, but authors may change it to match workplace convention.

# HTML
- Apostrophes (`'` [U+0027](http://www.fileformat.info/info/unicode/char/0027/index.htm)) should be right single quotes (`&rsquo;` `’` [U+203A](http://www.fileformat.info/info/unicode/char/203a/index.htm)) on important pages such as main home pages, technical documents, blog posts, etc. *? On regular pages ?, don't worry about it. The typographical precision is not worth the effort.*
- All self-closing tags should end in `/>`, not ` `` />` (no space before slash). And always use closing tags (XHTML format).

# CSS

- In Less source files, [heading names](#group-headings) and [Doc Blocks](#comments) will be block comments, using the notation `/* ... */`. All other comments are inline (`// ...` ).

## Property Formatting

Each property (style declaration) inside a block must be indented by 1 tab, plus optional additional spaces to vertically align vendor-specific prefixes.
The colon (`:` [U+003A](http://www.fileformat.info/info/unicode/char/003a/index.htm)) between the property name and value must not be preceded by any spaces, but must be followed by at least one space. Add spaces to vertically align similar property values.
Each value, including the last in the block, must be followed by a semicolon (`;` [U+003B](http://www.fileformat.info/info/unicode/char/003b/index.htm))

    .selector {
        padding: 0;
        margin:  0;
        -webkit-transform: translate(100px) rotate(20deg);
           -moz-transform: translate(100px) rotate(20deg);
                transform: translate(100px) rotate(20deg);
    }

## Selector Formatting

Each selector must appear on its own line, except in the case of combination selectors (child, descendant, sibling, etc.).
The opening brace of the block (`{` [U+007B](http://www.fileformat.info/info/unicode/char/007b/index.htm) must follow the last selector after one space, on the same line. The closing brace (`}` [U+007D](http://www.fileformat.info/info/unicode/char/007d/index.htm)) must be on its own line after the declarations in the block.
One exception to these selector rules is for similar selectors in, for example, a reset stylesheet. Another exception is if multiple style blocks in succession each contain one declaration or multiple parallel declarations.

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

## Stylesheet Anatomy

### Filename

The filename is indicated at the top of every Less stylesheet after imports and other such directives.
It is indented with 4 spaces (not 1 tab, even if the tab size is set to 4).
The lines above and below the filename contain equal signs (`=` [U+003D](http://www.fileformat.info/info/unicode/char/003d/index.htm)), extending 2 to the left and 2 to the right of the filename.
This comment uses the block comment notation so that it gets compiled into the CSS files.
The top line ends with a backslash (`\` [U+005C](http://www.fileformat.info/info/unicode/char/005c/index.htm)) and the bottom line begins with one, rather than using forward slashes, so that all 3 lines are the same comment.

    /*==============*\
        reset.less
    \*==============*/

### Table of Contents

After the filename, include a table of contents preceded by a blank line.
Each line on the table of contents represents a heading and is written as an `li` in Markdown format (preceded by a hyphen). Each is an inline comment.
Stylesheets only have 2 levels of headings: top-level and low-level (or h1 and h2 in terms of HTML). Any deeper levels will make the stylesheet too complex. If this is the case, the author is suggested to break up the Less file into multiple smaller files.
The top-level headings are in all-caps, and the low-level headings are first cap only.

    //Table of Contents
    //- HORIZONTAL GRID
    //    - Widths
    //    - Golden widths and margins
    //    - Lines and units
    //    - Automated box widths
    //    - Undo golden widths and margins
    //- VERTICAL GRID
    //    - Font size and line height
    //    - Padding, margin, border

### Group Headings

Top-level group headings are preceded by 2 blank lines.
The heading name is in all caps, preceded by the at-sign (`@` [U+0040](http://www.fileformat.info/info/unicode/char/0040/index.htm)), and enclosed in a block comment. The at-sign makes it easy to find(-and-replace) the section headings.
The lines above and below have a number of plus signs (`+` [U+002B](http://www.fileformat.info/info/unicode/char/002b/index.htm)) that extend out to the end of the heading name, but are inline comments. (The ending slashes are for stylistic purposes.)
This notation will compile the heading name, but not the surrounding plusses, into the output CSS file.

    //++++++++++++++++//
    /*@HORIZONTAL GRID*/
    //++++++++++++++++//

At the end of the top-level section, include the following inline comment:

    //++++ @end HORIZONTAL GRID ++++//
		
The end of the section doesn't need to be a block comment because it is typically followed by the start of the next section. Notice the four plus signs before and after the heading name.

Low-level group headings are preceded by 1 blank line.
The heading name is first cap only, also preceded by the at-sign, and also enclosed in a block comment.
The lines above and below have a number of hyphens (`-` [U+002D](http://www.fileformat.info/info/unicode/char/002d/index.htm)) that extend out to the end of the heading name.

    //-------//
    /*@Widths*/
    //-------//

At the end of the low-level section, include the following comment. Notice the four minus signs before and after the heading name.

    //---- @end Widths ----//		

### Comments

Small comments to and from developers (including yourself) must be inline comments (`// ...`). Besides the filename and headings as discussed above, CSS classes may have documentation comments, comments that describe the class, in a block comment. These comments are dubbed &ldquo;StyleDoc&rdquo; (a take on &ldquo;JavaDoc&rdquo;).

    /**
      * This is a StyleDoc comment. It describes a selector in more detail, its uses, etc.
      * Notice how the StyleDoc starts with the JavaDoc-style punctuation /** instead of simply /*.
      * Limit each line to about 80 to 100 chars width (depending on your preference or convention).
      * Precede every line with 2 spaces, 1 asterisk (* U+002A), and then another space,
    <em>unless inserting code examples as shown here.</em>
      *
      * The following Kramdown-styled dl is metadata describing the selector. There are no asterisks.
    @extends
    : .Parentclass (indicated by `.Parentclass.Thisclass` in the selector)
    @implements
    : .interface (indicated by `&:extend(.interface);` in the style definition)
    @mixesin
    : .usedmixin() (indicated by `.usedmixin()` in the style definition)
    @params
    : @mixinparam1 : description of parameter (use only for parametric Mixins)
    @tags
    : #tag1
    : #tag2
    : #tag3 (notice how each tag starts with # for easy finding-and-replacing)
    @author
    : John Doe
    @updated
    : 2014-04-07 (just put the most recent update, don't keep track of all of them)
      */
    .Parentclass.Thisclass {...}

