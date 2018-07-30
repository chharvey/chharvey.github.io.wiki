# Hyperlinks versus Buttons

## Features of Hyperlinks

The `<a>` element places an anchor in the document.
An `<a>` element may have an `[href]` attribute,
which indicates a resource related to the current document.
In this case, the element represents a hyperlink, which the UA may present to the user to follow.
(An `<a>` element without an `[href]` attribute represents something else,
discussed in another section below.)

Hyperlinks are one of the cornerstones of Internet usage:
their connections form the network of documents known as the World Wide Web.

A link provides a promise to the user: The user could copy/bookmark its reference,
open it in a new (private) window, and activate it using the **return** key.

There are additional advantages that links offer.

1. Most browsers expose the URL of the link’s resource to users on hover,
so that they can decide whether or not to navigate there before clicking
(helpful for detecting fraudulent sites).
2. Some extensions, like Safari’s Reader, work well with links,
allowing the user to open the resource in a special environment,
stripped of potentially distracting CSS and JS.
3. Links can also be preloaded, causing faster resource load time.

## Features of Buttons

A link “goes somewhere”, while a button “does something”.
A good design system does not conflate the two.

You should use the `<button>` element when you want something other than navigation to happen
on the current page.
Buttons lack functionality that comes intrinsically with links.
Buttons do not reference a document, and thus cannot expose it to users on hover.
Users cannot open buttons in a new window, save them as a bookmark, share them on social media, or
activate them using **return**.
(Rather, buttons are activated using the **spacebar** key, like all other form elements.)

On the other hand, buttons have functionality that links don’t have.

A `<button>` element can have the `[name]` and `[value]` attributes,
which are submitted along with form data if the button belongs to a form.
If a `<button>` is not a child of a `<form>`, the button can have a `[form]` attribute, which
specifies the form it belongs to.

There are different types of buttons, whose functions each give a promise to the user:

- `button[type="reset"]` resets all the fields in the button’s form to their default value
- `button[type="submit"]` submits the button’s form
- `button[type="button"]` does nothing, apart from any author-defined scripts
  (such as opening a dialog popup or modifying the DOM)

None of these promises are guaranteed by links.

# Styling

## Link Color

Like all foreground colors, link text color should have sufficient contrast with the background color.
Additionally, if *color alone* is used to convey where hyperlinks occur in prose,
then the link text color should also have sufficient contrast with surrounding non-link text color.
Read [Technique G183](https://www.w3.org/TR/WCAG20-TECHS/G183.html) for details.

- Background contrast ratio:
  - to meet AA  level: 4.5 normal; 3.0 large (18pt or 14pt bold)
  - to meet AAA level: 7.0 normal; 4.5 large (18pt or 14pt bold)
- Surrounding text contrast ratio:
  - 3.0 for all

## Button Style

To be consistent with most OS and native browser interfaces,
buttons should have rounded corners or some other 3D effect, a background color, and
an indication that it’s interactive (typically some type of hover/focus effect).

## Links and Buttons Should Not Look Similar

Links shouldn’t be styled like buttons, and buttons shouldn’t be styled like links.
Links and buttons have a somewhat standard visual appearance;
most browsers agree on their default styles.
While it’s okay to deviate slightly from those standards with your brand styles,
mixing the styles of native elements can be very confusing and even frustrating to users.
Put it this way: you wouldn’t put bullets on an ordered list, would you?

When a hyperlink *looks* like a button, users might not realize they’ll be taken away from
the current page upon click. If there’s any unsaved work, it could be lost.
Therefore, a common response of designers/developers is to simply
have the link open in a new window—also bad UX, but for reasons not discussed here.

When a button *looks* like a hyperlink, users will expect to be taken to a new page or resource.
They might expect to be able to bookmark the resource, or open it in a new tab,
returning to it at a more convenient time.
They might expect to be able to hit the **back** button to go back to a previous state.
None of these actions are possible with buttons.

By styling a button to look like a hyperlink, or vice versa, your design takes back a promise:
the promise that the native element had given to the user.
When you take back a promise, you lose your users’ trust.

## Cursors

The
[CSS Basic User Interface Module, Level 3](https://www.w3.org/TR/css-ui-3/#valdef-cursor-pointer)
specification says that the `pointer` value “indicates a link”, so
the `cursor: pointer;` style should be used for hyperlinks (`a[href]` elements) only.
Buttons and other form controls (radio buttons, drop-downs, etc.) should use `cursor: default;`,
(usually an arrow) to be consistent with native user interfaces.

Contrary to popular belief, the `pointer` cursor value does *not* mean ‘this is interactive’;
it means ‘this is a hyperlink’ and should thus only be used for hyperlinks.
The misconception that the `pointer` value should be used to indicate *any* interactivity at all
has an obscured origin, since at no time in the history of CSS has that been expressed in a specification.

Using a `pointer` cursor for non-links only blurs the line between
which elements are links and which are not, risking distrust of your users.

## Anchor Placeholders

It is recommended not to style `<a>` elements without the `[href]` attribute.
Such elements are “placeholder anchors”, which do not lead anywhere.
These placeholders should not be visibly discernible from surrounding prose,
as they merely represent placeholders for where hyperlinks *could* be placed,
or anchors whose references may change based on context.
Therefore, any styling of “live” hyperlinks should be done with the `a[href]` selector.
More information is available in the
[HTML Recommendation](https://www.w3.org/TR/html52/textlevel-semantics.html#the-a-element).

The reasoning behind this principle is that we might have a situation in which
a possible hyperlink may be added, which is not yet determined at compile time.
For example, this could be done via front-end script after the user loads the page,
or conditionally based on a database entry.
In these situations, we cannot change the element on the fly
(e.g. we cannot change a `<span>` to an `<a>`),
so it’s best to write an `<a>` element,
and than use logic to adjust the attributes if and when necessary.

You should also put the `[role="none presentation"]` attribute on anchor placeholders,
so that older assistive technology does not misidentify them as active hyperlinks.
When an anchor placeholder does become a live hyperlink, the `[href]` attribute should be added
(whose value is the target’s URL), and `[role]` should be removed.

# Code Examples

A link should not act like a button.
```html
WRONG: <a role="button" href="#" onclick="cart.add(product)">Add to Cart</a>
RIGHT: <button onclick="cart.add(product)">Add to Cart</button>
```

A button should not act like a link.
```html
WRONG: <button role="link" onclick="window.location.href = '/index.html'">Home</button>
RIGHT: <a href="/index.html">Home</a>
```

A link should not look like a button.
```css
/* WRONG */
a[href] {
  background: blue;
  color: white;
  border-radius: 0.5rem;
  text-decoration: none;
}
a[href]:hover {
  background: lightblue;
}
```

A button should not look like a link.
```css
/* WRONG */
button {
  border: 0;
  background: transparent;
  color: blue;
  text-decoration: underline;
}
button:hover {
  color: lightblue;
}
```

Differentiate between hyperlinks and anchor placeholders.
```html
before state change: <a role="none presentation"><img class="disabled" src="info.svg" alt=""/> details not available</a>
after  state change: <a href="./details.html"><img src="info.svg" alt=""/> more details</a>
```

An anchor placeholder should not look like a hyperlink.
```css
/* WRONG */
a {
  color: blue;
  text-decoration: underline;
}

/* RIGHT */
a[href] {
  color: blue;
  text-decoration: underline;
}
```
