# Pros and Cons for GitHub-Flavored Markdown vs Jade

(taken from [#52](https://github.com/chharvey/chharvey.github.io/issues/52#issuecomment-86838766))

 | GFM | Jade
--- | --- | ---
**Pros** | - pretty on GitHub - source concise - no compile necessary - no server access needed | - pretty on site - more control over html/css - variety of elements - allow js/mathjax - server access if allowed
**Cons** | - plaintext on live site - no control of css - no js/mathjax - not as many html elements | no view on GitHub - compile before pushing - source is verbose
**Verdict** | use GFM for drafts, api/documentation where styles/scripts are not that important | use Jade for articles, documents, blogs, style guides, lesson pages, etc.

Now, use GFM directly in Repo or on Wiki?

 | Repo | Wiki
--- | --- | ---
**Pros** | - same repository / commit history (if wanted) - possible filetree structure - create links to pages | - collaborate with public - different repository / commit history (if wanted)
**Cons** | - pushed to site as plaintext - included in package (if not wanted, but just use [npm\|git]ignore) | - no filetree structure - not available in package (if wanted)
**Verdict** | :white_check_mark: | :x: 


