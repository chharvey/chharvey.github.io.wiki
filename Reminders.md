# Source Formatting

- Apostrophes (`'`) should be right single quotes `&rsquo;` on important pages such as main home pages, technical documents, blog posts, etc. *? On regular pages ?, don't worry about it. The typographical precision is not worth the effort.*
- All self-closing tags should end in `/>`, not ` `` />` (no space before slash). And always use closing tags (XHTML format).

# Semantics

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
- All Latin abbreviations (*e.g.*, *i.e.*, *vs.*, *etc.*) should be wrapped with `i[lang="la"] > abbr[title]` with the `title` attribute being the Latin phrase. No need to include the translation. *Maybe use templates to automate this?*
- Use `b` explicitly for keywords/technical terms *only*.
- Use `i` explicitly for proper nouns/common phrases *only*.
- Don't use `hr` at all. Use `...</section><section>...` instead.
- `img[alt]` attributes should be descriptive.
