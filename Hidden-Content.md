method | clickable | tab&shy;able | screen reader | layout | SEO | animatable | notes
------ | --------- | -------- | ------------- | ------ | --- | ---------- | -----
`position: absolute; opacity: 0;` | :white_check_mark: | :white_check_mark: | :no_entry_sign: | collapsed | ? | opacity as a ‹number› |
`position: absolute; left: -999999px;` | :no_entry_sign: | :white_check_mark: | :white_check_mark: | collapsed | ? | as a ‹length-percentage› |
`display: block; text-indent: -999999px;` | :white_check_mark: | :white_check_mark: | :white_check_mark: | intact | ? | as a ‹length-percentage› |
`display: block; width: 0; height: 0; overflow: hidden;` | :no_entry_sign: | :white_check_mark: | :white_check_mark: | collapsed | ? | width, height, as ‹length›s | breaks lines if inline; preserves margins if block
`transform: scale(0);` | :no_entry_sign: | :white_check_mark: | :white_check_mark: | intact | ? | :white_check_mark: | browser support
`color: transparent;` | :white_check_mark: | :white_check_mark: | :white_check_mark: | intact | ? | as a ‹color› |
`font-size: 0;` | :no_entry_sign: | :white_check_mark: | :white_check_mark: | collapsed | ? | as a ‹length› | only works if dimensions aren’t set
`position: absolute; visibility: hidden;` | :no_entry_sign: | :no_entry_sign: | :no_entry_sign: | collapsed | ? | :no_entry_sign: |
`display: none;` | :no_entry_sign: | :no_entry_sign: | :no_entry_sign: | collapsed | ? | :no_entry_sign: |
`[aria-hidden="true"]` | :white_check_mark: | :white_check_mark: | :no_entry_sign: | intact | ? | :white_check_mark: | visual media is not affected
`[role="none"]` | :white_check_mark: | :white_check_mark: | :white_check_mark: | intact | ? | :white_check_mark: | removes the native role semantics of an element; visual media not affected
`[hidden]` | :no_entry_sign: | :no_entry_sign: | :no_entry_sign: | collapsed | ? | :no_entry_sign: | not revealed when CSS is disabled
`[title]` | :no_entry_sign: | :no_entry_sign: | :no_entry_sign: | collapsed | ? | :no_entry_sign: | not revealed when CSS is disabled

# Types of Hidden-ness

## Visually Hidden
Use positioning or sizing (most of the CSS methods above) to hide an element visually while still leaving it accessible to screen readers. This method is best for exposing elements that help users who are not able to perceive visual cues on the page, without distracting sighted users. An example of such an element is a [skip link](https://github.com/chharvey/chharvey.github.io/wiki/Accessible-Skip-Links).

## Accessibly Hidden
Use [`[aria-hidden="true"]`](https://www.w3.org/TR/wai-aria/states_and_properties#aria-hidden) to hide an element from assistive technology and the [accessibility tree](https://developers.google.com/web/fundamentals/accessibility/semantics-builtin/the-accessibility-tree). Depending on your stylesheet, these elements may still be exposed visually, and it is best practice to leave them as such. This method is best for elements that add visual flair to a page but are not semantically important and cannot be replaced with css-only solutions. For example, in [a button with an icon](https://github.com/chharvey/chharvey.github.io/wiki/Accessible-Icon-Links) *and text* (if the icon uses a glyph or ligature and cannot be presented with pure css), you should hide the icon from screen readers so as not to distract the listener. They will still receive the text content of the button.

## Role None
Adding `[role="none"]` to an element (or, [for browsers that don’t support it yet](https://www.w3.org/TR/wai-aria-1.1/#role-presentation-note-none), `[role="presentation"]`) removes the native role semantics of that element. Some elements have native role semantics built-in: the HTML `<article>` element, for example, is automatically associated with the `article` role, so there is no need to manually add the attribute `[role="article"]` to that element. Sometimes, though, you might have an `<article>` element that serves no semantic purpose. It could be eye candy, or it could exist only to fix a styling bug, etc. The `[role="none"]` attribute removes this automated role, effectively treating the element as a `<div>`. This is useful if, for whatever reason, you couldn’t rename the `<article>` to `<div>` yourself. Note that this attribute *does not hide the content* from any user.

## Semantically Hidden
Use the [html `[hidden]` attribute](https://www.w3.org/TR/html/editing.html#the-hidden-attribute) to hide the element completely from the front end, effectively removing it from  user agents’ rendering of the DOM. Elements with the `[hidden]` attribute are not exposed in any *presentation* (visual or otherwise), though they are still parsed and evaluated on the back end. Use this method on elements that are no longer, or not yet, relevant to the current browsing context, but that could possibly be exposed to the user at a later time.

Content that has already loaded but that is, e.g., only available after login should be semantically hidden from users before they’ve logged in. Another example is exposing a text field to a user only after a checkbox has been ticked. Since the text field is only relevant to the user once the checkbox is ticked, it should have the `[hidden]` attribute until the user ticks the box (the attribute can then be removed with Javascript).

Most browsers style `[hidden]` elements such that they are not visually exposed, and screen readers are supposed to do so as well. Thus it is not necessary to visually hide these elements or add `[aria-hidden="true"]` yourself. And unlike visually hidden elements, `[hidden]` elements are not shown at all, even when CSS is disabled.

**Note:** Be sure not to use `[hidden]` to hide content that you do not want evaluated by search engines and back-end tools like Structured Data parsers. This attribute hides content from the front end only, but the content could still influence SEO. There are ways of hiding content from SEO, which are not discussed in this article.

## Not Displayed
The CSS properties `display: none;`, `visibility: hidden;`, and `opacity: 0;` are tricky because they do not easily fit into any of the categories above. While these properties typically affect only visual media, some screen readers (driven by a rendering engine) have learnt to ignore these elements as well. However, DOM-driven screen readers and other semantic tools (such as HTML outliners) still expose these elements to users, and web crawlers still parse this data. So the exposure of these elements is inconsistent at best. Moreover, search engines like Google penalize sites that hide structured data from users—if data is going to be marked up, it should be visible and audible.

Therefore I would consider `display`, `visibility`, and `opacity` to be dynamic states that could change at any time during user interaction, and that wouldn’t require any semantic HTML attributes. For instance, use `display: none;` to hide the mobile menu button on large screens.

```css
@media screen and (min-width: 45em) {
  button.menu-button { display: none; }
}
```

Now instead, we could have written a JS function to add `[class="visually-hidden"]`, `[aria-hidden="true"]`, and `[hidden]` to the `button` element when the screen is larger than 45em. But this solution is semantically improper, unclean and heavy, and does not respect [progressive enhancement](https://alistapart.com/article/understandingprogressiveenhancement). With the simple media query above, we can visually hide the button and also hide it from *most* screen readers, while reaching every user agent supporting CSS. Since the button doesn’t semantically affect the document in any serious way (like a `section` or `h1` would do), it’s frankly okay if the other screen readers still render it. Not to mention, this solution is JS-free. (The same applies to `visibility` and `opacity`, with the difference being that they don’t necessarily collapse layout.)
