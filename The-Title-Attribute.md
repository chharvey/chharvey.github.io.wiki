The `title` attribute is a <dfn>global attribute</dfn>, meaning it is allowed on all HTML elements.
In general, the attribute <q cite="https://www.w3.org/TR/html52/dom.html#the-title-attribute">represents advisory information for the element</q>.
This definition is quite vague, so authors have learned to use it flexibly.

Almost all modern browsers render this attribute by displaying its value as a tooltip,
a small text box that appears when the mouse cursor hovers over the element.
Unfortunately, most user agents do nothing more, leaving it inaccessible to keyboard-only users,
touchscreen users, and people using screen readers.
Therefore, [relying on the `title` attribute to convey important information is discouraged](https://www.mediacurrent.com/blog/dont-rely-title-attribute-accessibility/).

That being said, there are some small use cases *for* using the `title` attribute.
Some of these cases take advantage of the defined global semantics, improving accessibility, while
others illustrate more specific usages defined by the HTML Specification.

## (Almost) Never Use `title` on Links

As stated above, [the `title` attribute is not very accessible](https://silktide.com/i-thought-title-text-improved-accessibility-i-was-wrong/).
Additionally, it offers no <abbr title="Search Engine Optimization">SEO</abbr> benefits.
Still, authors fill in this field because it is available in most <abbr title="Content Management System">CMS</abbr>s.

<figure>
<h3 id="example-bad-link-title"><strong>Bad</strong> Example:</h3>
<pre>
Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
Digital access to both ASCE/SEI 7-16 and 7-10.
&lt;a href="//asce7.info" title="Learn More"&gt;Learn More&lt;/a&gt;.
</pre>
<figcaption><p>The link text “Learn More” is duplicated into the <code>title</code> attribute.
	It is not perceivable to all users, and when it <em>is</em> perceivable, it’s redundant,
	and possibly annoying. This usage of the <code>title</code> attribute is utterly useless.
	Furthermore, the link text “Learn More” is not meaningful.</p></figcaption>
</figure>

Instead of using `title`, authors should include descriptive information in the link text itself.
Not only will this text be perceivable to everyone, but it is more helpful when skimming or
“tabbing through” a page, and it also bumps up your search engine rankings.

<figure>
<h3 id="example-good-link-short">Good Example (link text short enough):</h3>
<pre>
Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
Digital access to both &lt;a href="//asce7.info"&gt;ASCE/SEI 7-16 and 7-10&lt;/a&gt;.
</pre>
<figcaption><p>The link contains meaningful text, and is short enough that it makes a good link.</p></figcaption>
</figure>

Sometimes there is no way around having a long description in the link text.
When a hyperlink is longer than a single phrase, it can be annoying or confusing to users.
Here we can use the `aria-label` attribute, which will be exposed to assistive technology
while being hidden from visual agents.
We can put our long descriptive text in `aria-label`, while keeping our visual link text nice and short.

<figure>
<h3 id="example-good-link-long">Good Example (link text too long):</h3>
<pre>
Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
Digital access to both ASCE/SEI 7-16 and 7-10.
&lt;a href="//asce7.info" aria-label="Access the Documents"&gt;Learn More&lt;/a&gt;.
</pre>
<figcaption><p>Users with screen readers will hear “Access the Documents”,
	while sighted users will see “Learn More”.
	This technique is useful when we would otherwise have a link that is too long
	(containing more than a single phrase).</p></figcaption>
</figure>


There is one case in which using `title` on a link is acceptable:
only when the link does not contain textual content.
In such cases, the link could be styled with CSS, or it might contain an image.
Because CSS and imagery should not be relied upon to convey meaningful content though,
the `title` attribute may be used as alternative text.

<figure>
<h3 id="example-good-link-empty">Good Example (empty link / link with empty elements):</h3>
<pre>
&lt;a title="Home" href="/"&gt;&lt;i class="glyphicons glyphicons-home"&gt;&lt;/i&gt;&lt;/a&gt;
</pre>
<figcaption><p>The <code>title</code> attribute labels an empty element. We should use <code>title</code>
	instead of <code>aria-label</code> so that its value is exposed to users who aren’t using a screen reader.
	In this example, screen readers will read the value of <code>title</code>.
	(Read why in the next section.)</p></figcaption>
</figure>

<figure>
<h3 id="example-good-link-image">Good Example (link containing an image):</h3>
<pre>
&lt;a title="Home" href="/"&gt;&lt;img alt="Home" src="logo.png"/&gt;&lt;/a&gt;
</pre>
<figcaption><p>In this case, <code>title</code> is needed in addition to <code>alt</code>, because
	<code>alt</code> is only exposed to those using a screen reader, or those who can’t/don’t
	download the image. For everyone else, since we cannot rely on iconography (not everyone knows
	that a “house” icon or the site logo represents the home page), <code>title</code> is needed
	to convey this information.</p></figcaption>
</figure>

## `title` is Used in the Accessible Name Calculation

Assistive technology does many great things.
One important thing it does for each element is it calculates the Accessible Name of the element, which serves as the element’s label.

[To calculate the Accessible Name](https://www.w3.org/TR/wai-aria-1.1/#namecalculation)
of an element, assistive technology will:

1. first check to see if the element has the `aria-label` attribute, and if it does, it uses the text content of that attribute. If it cannot find that, then
2. it looks for the `aria-labelledby` attribute, which points to another element on the page, and uses *that* element’s text content. If it cannot find that,
3. it will sometimes try to read the element’s text content (e.g., for headings and links). If the element does not have any text content,
4. it looks for `alt` (on images), and then
5. the `title` attribute.

As you can see, the value of `title` is used in computing the Accessible Name of an element,
but it has the lowest precedence.

## `title` Has Special Semantics on Some Elements

Even though `title` is a global attribute, it has a special meaning when used on certain elements.
We discuss these special cases here. Note that these cases do not repair the
[accessibility concerns](https://developer.paciellogroup.com/blog/2013/01/using-the-html-title-attribute-updated/)
mentioned above.
Authors may use `title` as described below,
but are still encouraged to provide alternative representations that are accessible to all users.

### Abbreviation Titles

The `title` attribute on an
[`<abbr>` element](https://www.w3.org/TR/html52/textlevel-semantics.html#element-attrdef-abbr-title)
specifies the expansion of the abbreviation.
Some user agents have default styles for this element’s attribute.

<figure>
<pre>
&lt;abbr title="American Society of Civil Engineers"&gt;ASCE&lt;/abbr&gt;
</pre>
<figcaption><p>“ASCE” is an abbreviation (technically, an initialism) of “American Society of Civil Engineers”.</p></figcaption>
</figure>

### Definition Titles

The `title` attribute on a
[`<dfn>` element](https://www.w3.org/TR/html52/textlevel-semantics.html#element-attrdef-dfn-title)
specifies the exact term being defined.
This is useful when you want to define a word while displaying it in a different form or tense.

<figure>
<pre>
An important step in our process is &lt;dfn title="templatize"&gt;templatizing&lt;/dfn&gt;
page layouts, and by that we mean looking at similar (but not identical) page layouts and
creating a single template that satisfies all of them.
</pre>
<figcaption><p>The actual term being defined is “templatize”, but the form we want is a gerund: “templatizing”.</p></figcaption>
</figure>

### Input Titles

The `title` attribute on an
[`<input>` element](https://www.w3.org/TR/html52/sec-forms.html#element-attrdef-input-title)
with a `pattern` attribute specifies a human-readable description of that `pattern` attribute’s value.

<figure>
<pre>
&lt;input type="text" pattern="[0-9][A-Z]{3}"
	title="A single digit followed by three uppercase letters."/&gt;
</pre>
<figcaption><p>The natural-language phrase “A single digit followed by three uppercase letters”
	describes the RegEx pattern “<code>[0-9][A-Z]{3}</code>”.</p></figcaption>
</figure>
