There are three main methods of marking up a link with an icon:
using a background image, using a foreground image, or using a unicode character.

# Background Image
The first method styles the link with a background image (or a sprite).
The background image may be of any format, but PNG and SVG are most common.
Since there is no text content inside the link, *you must provide hidden text*.

```html
<a class="c-Icon  c-Icon--twitter" href="//twitter.com/">
  <span class="h-Hidden">follow us on Twitter</span>
</a>
```
```css
.c-Icon { /* sizing, color, hover effects, etc. for ALL icons */ }
.c-Icon--twitter { background-image: url('twitter-bird.svg'); }
.h-Hidden { position: absolute; left: -999999px; }
```
Here, `.c-Icon` and `.c-Icon--twitter` set up the style for the link, giving it the background image.
(Don’t worry about the class names if you aren’t familiar with [BEM](https://en.bem.info/methodology/naming-convention/).)
The class `.h-Hidden` can be styled many different ways to hide text, but the simplest is
absolutely positioning it -999999px to the left.
When CSS fails, the background image does not appear but the alternative text is shown.

# Foreground Image / SVG
The foreground method is very simple. Just include the `<svg>` or `<img>` element within the link.
Include the `[aria-label]` attribute to provide alternative text for assistive technology, or
in the case of `<img>`, use the `[alt]` attribute instead.
```html
<a href="//twitter.com/" aria-label="follow us on Twitter">
  <svg>...</svg>
</a>
<a href="//twitter.com/">
  <img src="twitter-bird.svg" alt="follow us on Twitter"/>
</a>
```
If CSS fails, the SVG/image will still be shown, even if it is not styled or sized correctly.
If the image fails to download, the alt text will be exposed.
(`[aria-label]` is on the `a` element instead of the `svg` element.)

## Using Microdata
Sometimes it is advantageous to mark up content with microdata.
For example, the image might be a logo to a company, with the alt text as the company name.
You can mark up the link and image elements with microdata, but unfortunately,
you cannot do so to attributes themselves. Thus you will need to
include the company name in another element, ideally a hidden element. Since the text is
“redundant alternative text” (a warning in accessibility checkers), it must be hidden from
both visual and non-visual agents.
The two simplest options for doing so are with a `span{display:none}`, or with a `meta`.
```html
<span itemscope="" itemtype="http://schema.org/Organization">
  <a href="//twitter.com/" itemprop="url">
    <img src="twitter-bird.svg" alt="Twitter, Inc." itemprop="logo"/>
    <span class="-d-n" itemprop="name">Twitter, <abbr title="Incorporated">Inc.</abbr></span>
  </a>
</span>
<span itemscope="" itemtype="http://schema.org/Organization">
  <a href="//twitter.com/" itemprop="url">
    <img src="twitter-bird.svg" alt="Twitter, Inc." itemprop="logo"/>
    <meta content="Twitter, Inc." itemprop="name"/>
  </a>
</span>
```
```css
.-d-n { display: none; }
```
The style `display:none` hides the element from all renderers, including screen readers,
which is why this is a better alternative to the auditorially-exposed `.h-Hidden` class.
Use this on an element if you need to include more rich markup (e.g. an abbreviation shown above),
but if the content is plain-text only, the `meta` element is sufficient; it is hidden by default.

# Unicode Character
The third method uses a Unicode character to produce the icon, which is styled in a font set.
The character acts as a hieroglyph or pictogram.

There are 3 options for this method: directly typing the character’s codepoint, using a ligature that transforms text into a character, or using CSS `content` on a pseudo-element.

## Codepoint
The character is written in text content. Include both `[aria-label]` *and* `[title]`.
```html
<a href="//twitter.com/">
  <i class="c-Icon" aria-label="follow us on Twitter" title="follow us on Twitter">&#xE032;</i><!-- twitter bird -->
</a>
```
The hex number `E032` is the Unicode value of the character. The character will be rendered,
and if in the correct font, it will appear as the desired glyph.
If CSS fails, the character is still shown, but only if the user already has the font installed,
or if the webfont was downloaded before CSS failed.
If CSS and the webfont both fail to download, the user will see a very unhelpful rectangle.
Since `[aria-label]` is useless to users without assistive tech, `[title]` provides a fallback.

## Ligature
This is almost identical to the first option, but we type regular ASCII text instead of a codepoint.
The ligature transforms the text into a Unicode character.
Include `[aria-label]` for alt text.
```html
<a href="//twitter.com/">
  <i class="c-Icon" aria-label="follow us on Twitter">twitter_bird</i>
</a>
```
If CSS fails, the text content (in this case, `twitter_bird`) is not transformed via ligature,
and is exposed to the user. Therefore we do not need the `[title]` attribute.

A ligature is a mechanism that replaces two or more adjacent glyphs with another one.
You can see this happen with the characters 'fi', 'ff', 'tt', etc. in some high quality fonts.
For icons, a ligature will replace a keyword with the pictogram desired. For example,
the text `twitter_bird` might be replaced with a pictogram of a bird, or
`home` might be replaced with a pictogram of a house.
Read
[“Bulletproof Accessible Icon Fonts”](https://www.filamentgroup.com/lab/bulletproof_icon_fonts.html)
to find out more.
(Also see [Wikipedia](https://en.wikipedia.org/wiki/Typographic_ligature).)

## CSS Pseudo-Element
The character is prepended via CSS `::before` pseudo-element.
As in the **Background Image** method, this method relies entirely on CSS, and there is no text content,
so a visually hidden element is required.
```html
<a href="//twitter.com/">
  <i class="c-Icon  c-Icon--twitter"></i>
  <span class="h-Hidden">follow us on Twitter</span>
</a>
```
```css
.c-Icon--twitter::before { content: '\E032'; }
```
