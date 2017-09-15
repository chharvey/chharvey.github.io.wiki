# Pros and Cons for GitHub-Flavored Markdown vs Pug

(taken from [#52](https://github.com/chharvey/chharvey.github.io/issues/52#issuecomment-86838766))

Write in GFM or Pug?

| | GFM | Pug
--- | --- | ---
**Pros** | - pretty on GitHub - source concise - no compile necessary - no server access needed | - pretty on site - more control over html/css - variety of elements - allow js/mathjax - server access if allowed
**Cons** | - plaintext on live site - no control of css - no js/mathjax - not as many html elements | no view on GitHub - compile before pushing - source is verbose (can’t focus on just content)
**Verdict** | use GFM for drafts, api/documentation, blog posts, where styles/scripts are not that important | use Pug for articles, documents, specs, style guides, lesson pages, etc.

Where is GFM served?

| | Repo | Wiki | Gist
--- | --- | --- | ----
**Pros** | - same repository / commit history (if wanted) - possible filetree structure - create links to pages | - collaborate with public - different repository / commit history (if wanted) | not affiliated with repo
**Cons** | - pushed to site as plaintext - included in package (if not wanted, but just use {npm,git}ignore) | - no filetree structure - not available in package (if wanted) | separate commits for each file
**Verdict** | serve api doc in the repo | serve blog posts on Wiki | serve real code on Gist
