The `rel` attribute is specified on the `a` element to add certain semantics to anchors.
On a hyperlink, [the <code>rel</code> attribute](https://www.w3.org/TR/html52/links.html#element-attrdef-a-rel)
describes the relationship between the linked resource and the current document.
Values of `rel` give machines data on how resources are connected, and can enhance user experience
as well as <abbr title="search engine optimization">SEO</abbr>.

Below are common keywords that content editors can use on hyperlinks in body copy.
Note that several keywords may be provided for the value of `rel`, as long as they are space-separated.
The order of keywords is not relevant. All keywords are optional.

Example: `<a rel="external nofollow noopener prefetch" href="https://example.com/">click here>/a>`

- **`external`:** Indicates the link is external: it points to a resource outside of the current site’s domain.
	There is no standard behavior attached to this keyword, but it can be beneficial to some browsers,
	assistive technology, and author-defined scripts.

- **`nofollow`:** Tells search engines not to crawl the linked document. Use only on links that authors/stakeholders
	**do not endorse**, i.e. links that you are obligated to provide (e.g., for legal or financial reasons),
	but would rather not if given the choice.

- **`noopener`:** Tells browsers to nullify the `window.opener` property of the current tab, so that the site
	in the new tab cannot access the old tab. Authors are **strongly encouraged** to use this value
	on links that open in a new tab, as it is an essential security measure.
	This value is allowed only on links with `[target="_blank"]`.

- **`prefetch`:** Tells browsers to fetch the linked resource when the current page loads (before the user actually
	clicks the link). Use this on links that you are certain the user will click, or links that
	are required, such as a logical progression of parts in a series. This speeds up the load time
	of the linked resource, but slows down load time of the current page. **Warning: use this keyword
	sparingly, as overuse will cause the browser to fetch too many resources and create lag.**
	Authors should use this value only on resources they *know* that all users will require.

## Examples

1. Put `[rel="external"]` on links that point to a resource outside the current domain.
	```html
	<a rel="external" href="https://other-domain.com/"> visit our competitor </a>
	```
2. Put `[rel="nofollow"]` on links that we are only obligated to provide, such as sponsorships or legal information.
	```html
	<a rel="nofollow external" href="https://goike.com/"> sponsored by Goike </a>
	```
3. Put `[rel="noopener"]` on links that open in a new tab or window.
	```html
	<a rel="noopener" target="_blank" href="./form-directions.html">
		directions for filling out this form (opens in new window)
	</a>
	```
4. Put `[rel="prefetch"]` to fetch the resource early.
	```html
	<a rel="prefetch" href="./step-1.html"> previous step </a>
	currently on: <b> Step 2 </b>
	<a rel="prefetch" href="./step-3.html"> next step </a>
	```
