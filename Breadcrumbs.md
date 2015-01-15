*It is recommended you read through [Page Relationships](https://github.com/chharvey/chharvey.github.io/wiki/Page-Relationships) before this page.*

Each page must contain exactly one **breadcrumb tree**. This will take the form of a `nav.Bc`
*after* the `main` Element. (It must be outside because site-wide navigation is not particular
to the current page&rsquo;s content&mdash;which is what `main` is for, and it must be after so that
the main content will load beforehand.) This `nav.Bc` must contain only and exactly two Elements,
in the following order:

1. one `ol.Anc`, which contains all the *logical ancestors* (including the logical parent) of the page,
in order of the &ldquo;semantic filetree&rdquo; from top to bottom (the home page is first and the
parent page is last);
2. one `ul.Child`, which contains all the *logical children* of the page, in any order (again,
in an order that makes sense if applicable). There will be no links to non-child descendants
in the breadcrumb tree.

Each of the two lists above must contain only and at least zero list items (`li` Elements),
with each item containing only and exactly one link (represented by an `a.Crumb` Object),
with one exception described below.
The links on a page&rsquo;s breadcrumbs list correspond to the logical relatives of that page.
As such, each `a` Element must have the `rel` attribute specified, whose value corresponds to
the type of
[hierarchical relationship](https://github.com/chharvey/chharvey.github.io/wiki/Page-Relationships)
between the current page and the linked page.

Furthermore, the `ol.Anc > li` containing `a[rel="this"]` will also contain one `ul.Sib`, which
contains all the *logical siblings* of the page (excluding the current page itself), in any order
(though the order is not relevant, the author may choose to order the siblings in a way that makes
sense, such as a sequence of documents if applicable).

The code below is an example of a page with a breadcrumb tree.

    <html>
    <head>...</head>
    <body>
    <main> ... specific page content here ... </main>
    ... site-wide content here (banners, footers, etc.) ...
    <nav class="Bc">
        <ol class="Anc">
            <li><a class="Crumb" rel="top"      href="/">Home</a></li>
            <li><a class="Crumb" rel="ancestor" href="/iphone/">iPhone</a></li>
            <li><a class="Crumb" rel="parent"   href="/iphone/5s/">iPhone 5s</a></li>
            <li>
              <a class="Crumb" rel="this" href="/iphone/5s/features/">iPhone 5s Features</a>
              <ul class="Sib">
                  <li><a class="Crumb" rel="sibling" href="/iphone/5s/design/">iPhone 5s Design</a></li>
                  <li><a class="Crumb" rel="sibling" href="/iphone/5s/videos/">iPhone 5s Videos</a></li>
              </ul>
            </li>
        </ol>
        <ul class="Child">
            <li><a class="Crumb" rel="child" href="/iphone/5s/features/touchid/">iPhone 5s Touch ID</a></li>
            <li><a class="Crumb" rel="child" href="/iphone/5s/features/isight/">iPhone 5s iSight Camera</a></li>
        </ul>
    </nav>
    </body>
    </html>
