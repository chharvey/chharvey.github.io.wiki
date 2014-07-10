Commenting your code is important for many reasons, many of which go beyond the scope of this page. To be brief though, comments are good:

- They can be quick reminders for yourself.
- They can be temporary to-do items.
- They let you document things for other people without having to go outside the source file.

Let's focus on that last one. Unfortunately, there really is no standardized way to document CSS class use, like there is for, say, Java. There are methods out there, such as OOCSS and BEM notation, but I think we need a method that all developers can agree on to avoid ambiguity and promote consistency. Therefore this proposal defines a standard way to document CSS selectors (mostly classes) and their intended uses in HTML.

__This method is dubbed *StyleDoc*__ (a take on &ldquo;JavaDoc&rdquo;).

***This page needs further work. The example below is just a draft.***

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