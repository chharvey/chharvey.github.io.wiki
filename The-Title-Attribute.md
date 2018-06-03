<p>The <code>title</code> attribute is a <dfn>global attribute</dfn>, meaning it is allowed on all HTML elements. In general, the attribute <q cite="https://www.w3.org/TR/html52/dom.html#the-title-attribute">represents advisory information for the element</q>. This definition is quite vague, so authors have learned to use it flexibly.</p>

<p>Almost all modern browsers render this attribute by displaying its value as a tooltip, a small text box that appears when the mouse cursor hovers over the element. Unfortunately, most user agents do nothing more, leaving it inaccessible to keyboard-only users, touchscreen users, and people using screen readers. Therefore, <a href="https://www.mediacurrent.com/blog/dont-rely-title-attribute-accessibility/" rel="external">relying on the <code>title</code> attribute to convey important information is discouraged</a>.</p>

<p>That being said, there are some small use cases <em>for</em> using the <code>title</code> attribute. Some of these cases take advantage of the defined global semantics, improving accessibility, while others illustrate more specific usages defined by the HTML Specification.</p>

<h2 id="almost-never-use-link-titles">(Almost) Never Use <code>title</code> on Links</h2>

<p>As stated above, <a href="https://silktide.com/i-thought-title-text-improved-accessibility-i-was-wrong/" rel="external">the <code>title</code> attribute is not very accessible</a>. Additionally, it offers no <abbr title="Search Engine Optimization">SEO</abbr> benefits. Still, authors fill in this field because it is available in most <abbr title="Content Management System">CMS</abbr>s.</p>

<p>Instead of using <code>title</code>, authors should include descriptive information in the link text itself. Not only will this text be perceivable to everyone, but it is more helpful when skimming or “tabbing through” a page, and it also bumps up your search engine rankings.</p>

<p>Sometimes there is no way around having a long description in the link text. When a hyperlink is longer than a single phrase, it can be annoying or confusing to users. Here is where we can use the <code>aria-label</code> attribute, which will be exposed to assistive technology while being hidden from visual agents. We can put our long descriptive text in <code>aria-label</code>, while keeping our visual link text nice and short. There’s an example of this below.</p>

<p>There is one case in which using <code>title</code> on a link is acceptable: only when the link does not contain textual content. In such cases, the link could be styled with CSS, or it might contain an image. Because CSS and imagery should not be relied upon to convey meaningful content though, the <code>title</code> attribute may be used as alternative text.</p>

<h3 id="link-title-examples">Examples of Link Titles</h3>

<figure><h4 id="example-bad-link-title"><strong>Bad</strong> Example:</h4>

<pre>  Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
  Digital access to both ASCE/SEI 7-16 and 7-10.
  &lt;a href="//asce7.info" title="Learn More"&gt;Learn More&lt;/a&gt;.
</pre>

<figcaption>The link text “Learn More” is duplicated into the <code>title</code> attribute. It is not perceivable to all users, and when it <em>is</em> perceivable, it’s redundant, and possibly annoying. This usage of the <code>title</code> attribute is utterly useless. Furthermore, the link text “Learn More” is not meaningful.</figcaption></figure><figure><h4 id="example-good-link-short">Good Example (link text short enough):</h4>

<pre>  Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
  Digital access to both &lt;a href="//asce7.info"&gt;ASCE/SEI 7-16 and 7-10&lt;/a&gt;.
</pre>

<figcaption>The link contains meaningful text, and is short enough that it makes a good link.</figcaption></figure><figure><h4 id="example-good-link-long">Good Example (link text too long):</h4>

<pre>  Minimum Design Loads and Associated Criteria for Buildings and Other Structures.
  Digital access to both ASCE/SEI 7-16 and 7-10.
  &lt;a href="//asce7.info" aria-label="Access the Documents"&gt;Learn More&lt;/a&gt;.
</pre>

<figcaption>Users with screen readers will hear “Access the Documents”, while sighted users will see “Learn More”. This technique is useful when we would otherwise have a link that is too long (containing more than a single phrase).</figcaption></figure><figure><h4 id="example-good-link-empty">Good Example (empty link / link with empty elements):</h4>

<pre>  &lt;a title="Home" href="/"&gt;&lt;i class="glyphicons glyphicons-home"&gt;&lt;/i&gt;&lt;/a&gt;
</pre>

<figcaption>The <code>title</code> attribute labels an empty element. We should use <code>title</code> instead of <code>aria-label</code> so that its value is exposed to users not using a screen reader. In this example, screen readers will read the value of <code>title</code>. (Read why in the next section.)</figcaption></figure><figure><h4 id="example-good-link-image">Good Example (link containing an image):</h4>

<pre>  &lt;a title="Home" href="/"&gt;&lt;img alt="Home" src="logo.png"/&gt;&lt;/a&gt;
</pre>

<figcaption>In this case, <code>title</code> is needed in addition to <code>alt</code>, because <code>alt</code> is only exposed to those using a screen reader, or those who can’t or don’t download the image. For everyone else, since we cannot rely on iconography (not all users know that a “house” icon or the site logo represents the home page), <code>title</code> is needed to convey this information.</figcaption></figure><h2><code>title</code> is Used in the Accessible Name Calculation</h2>

<p>Assistive technology does many great things. One important thing it does for each element is it calculates the Accessible Name of the element, which serves as the element’s label.</p>

<p><a href="https://www.w3.org/TR/wai-aria-1.1/#namecalculation" rel="external">To calculate the Accessible Name</a> of an element, assistive technology will:</p>

<ol><li>first check to see if the element has the <code>aria-label</code> attribute, and if it does, it uses the text content of that attribute. If it cannot find that, then</li>
	<li>it looks for the <code>aria-labelledby</code> attribute, which points to another element on the page, and uses <em>that</em> element’s text content. If it cannot find that,</li>
	<li>it will sometimes try to read the element’s text content (e.g., for headings and links). If the element does not have any text content,</li>
	<li>it looks for <code>alt</code> (on images), and then</li>
	<li>the <code>title</code> attribute.</li>
</ol><p>As you can see, the value of <code>title</code> is used in computing the Accessible Name of an element, but it has the lowest precedence.</p>

<h2 id="special-title-semantics"><code>title</code> Has Special Semantics on Some Elements</h2>

<p>Even though <code>title</code> is a global attribute, it has a special meaning when used on certain elements. We discuss these special cases here. Note that these cases do not repair the <a href="https://developer.paciellogroup.com/blog/2013/01/using-the-html-title-attribute-updated/" rel="external">accessibility concerns</a> mentioned above. Authors may use <code>title</code> as described below, but are still encouraged to provide alternative representations that are accessible to all users.</p>

<h3 id="abbr">Abbreviation Titles</h3>

<p>The <code>title</code> attribute on an <a href="https://www.w3.org/TR/html52/textlevel-semantics.html#element-attrdef-abbr-title" rel="external"><code>&lt;abbr&gt;</code> element</a> specifies the expansion of the abbreviation. Some user agents have default styles for this element’s attribute.</p>

<figure><pre>  &lt;abbr title="American Society of Civil Engineers"&gt;ASCE&lt;/abbr&gt;
</pre>
</figure><h3 id="dfn">Definition Titles</h3>

<p>The <code>title</code> attribute on a <a href="https://www.w3.org/TR/html52/textlevel-semantics.html#element-attrdef-dfn-title" rel="external"><code>&lt;dfn&gt;</code> element</a> specifies the exact term being defined. This is useful when you want to define a word while displaying it in a different form or tense.</p>

<figure><pre>  An important step in our process is &lt;dfn title="templatize"&gt;templatizing&lt;/dfn&gt; page layouts,
  and by that I mean looking at similar (but not identical) page layouts and
  creating a single template that satisfies all of them.
</pre>
</figure><h3 id="input">Input Titles</h3>

<p>The <code>title</code> attribute on an <a href="https://www.w3.org/TR/html52/sec-forms.html#element-attrdef-input-title" rel="exteranal"><code>&lt;input&gt;</code> element</a> with a <code>pattern</code> attribute specifies a human-readable description of that <code>pattern</code> attribute’s value.</p>

<figure><pre>  &lt;input type="text" pattern="[0-9][A-Z]{3}"
    title="A digit followed by three uppercase letters."/&gt;
</pre>
</figure>