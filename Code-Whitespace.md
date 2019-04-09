# Whitespace, Indentation, and Line Breaks

## Contents
1. [General Rules](#general-rules)
2. [Examples](#examples)
3. [HTML Specifics](#html-specifics)
4. [CSS Specifics](#css-specifics)
5. [JS Specifics](#js-specifics)



## General Rules

### Whitespace
- Use whitespace consistently and to improve code readability.
- Never leave trailing whitespace at the end of a line.
- When refactoring whitespace, more readable code takes precedence over more useful diffs.
	That is, whitespace should be updated when refactoring, even if it makes the diff longer.
	(Some diff tools can ignore whitespace-only changes.)

### Indentation
- Use tabs for indentation; use spaces for vertical alignment.
- Use exactly 1 tab per indentation level *(see Aside below)*.
- Use tabs for indentation only (not for any other reason).
- Never proceed a sequence of tabs with any character other than a new line.
- A sequence of tabs may be followed by a sequence of spaces, for vertically aligning text.

### Line Breaks
- In code, use blank lines only to separate code structures and improve readability.
- Always leave a single blank line appended to the end of a file.
- Keep lines of all code between 75–90 characters long to maximize readability.
- Line breaks may be omitted when multiple, parallel code structures can fit on one line.
- Line breaks may be added to improve readability and produce more useful diffs.

### Writing Prose
- When writing long passages of prose (in HTML, Markdown, etc.), use hard line breaks
	to wrap text. Never let text soft-wrap or run over 100 characters per line.
- Where possible, insert line breaks between sentences, phrases, clauses, etc.,
	and not in the middle of them.
- Never follow a one- or two-letter word with a line break.
	Line breaks may follow three-letter words, but only rarely.

*Aside: Tabs are more accessible and semantic than spaces are for indentation.
Users with different visual preferences can use CSS to adjust the width of the tab character,
and future machines could understand the tab as an indentation level,
where that matters (e.g., in whitespace-sensitive coding languages).*



## Examples
- Always put spaces directly inside one-line curly braces, and following colons, semicolons, and commas.
	(Exception: omit spaces inside empty curly braces.)
	```html
	<style>
		.column-5 { width: 20%; margin-left: 80%; }
		.column-6 {}
	</style>
	<span style="background-color: white; color: black;"></span>
	<script>
		function nullify(x, y, ...z) { return (console.log(x, y, ...z), null) }
		nullify(1, 2, 3, 4, 5)
		var obj = { one: 1, two: 2, three: 3 }
		var obj2 = {}
	</script>
	```
- Spaces may either be inserted or omitted from one-line square brackets, whichever makes the code more readable.
	```js
	var arr = [1, 2, 3]
	var arr = [ 1, 2, 3 ]
	```
- Never put spaces directly inside parentheses.
	```js
	function nullify(x, y, ...z) { return (console.log(x, y, ...z), null) }
	nullify(1, 2, 3, 4, 5)
	```
- Precede colons, semicolons, and commas with aligning spaces when there are differences,
	but not when there are similarities.
	```js
		var obj = {
			one   : 1,
			two   : 2,
			three : 3,
			//   ^ space before all colons
		}
		var arr = [
			'one'   , 'two'   , 'three' ,
			'four'  , 'five'  , 'six'   ,
			'seven' , 'eight' , 'nine'  ,
			//     ^ space before all commas
		]
	```
	```css
		.column-1 { width: 100%     ; margin-left:  0%     ; }
		.column-2 { width:  50%     ; margin-left: 50%     ; }
		.column-3 { width:  33.333% ; margin-left: 66.667% ; }
		.column-4 { width:  25%     ; margin-left: 75%     ; }
		/*                         ^ space before all semicolons */
		/*               ^ no space before colons, because the properties are the same */
	```
- Use spaces to vertically align text.
	Notice how the aligning spaces follow the indenting tabs. That’s allowed.
	```css
	.selector {
			background-image: linear-gradient(#fff, #ccc),
			                  linear-gradient(#f3c, #4ec);
			box-shadow: 1px 1px 1px     #000      ,
			            2px 2px 1px 1px #ccc inset;
			-webkit-transform: translate(100px) rotate(20deg);
			   -moz-transform: translate(100px) rotate(20deg);
			        transform: translate(100px) rotate(20deg);
		}
	```
	```json
	[
		{ "name": "twitter" , "url": "//twitter.com/god"    , "text": "Follow God on Twitter"        },
		{ "name": "google"  , "url": "//plus.google.com/god", "text": "Follow God on Google+"        },
		{ "name": "facebook", "url": "//facebook.com/god"   , "text": "Like God on Facebook"         },
		{ "name": "linkedin", "url": "//linkedin.com/god"   , "text": "Connect with God on LinkedIn" },
		{ "name": "youtube" , "url": "//youtube.com/god"    , "text": "Watch God on YouTube"         }
	]
	```
- Put spaces around math, logic, binary, and ternary operators. Never around unary operators.
	```js
	if (!adopted && (adopted !== false)) throw new Error()
	var arr0 = (adopted) ? [1, 2, 3] : [4, 5, 6]
	for (let i = 0; i <= arr0.length - 1; i++) {;}
	let x = -i + 1
	function nullify(x, y, ...z) { return null }
	nullify(1, 2, ...[3, 4, 5])
	```
	Exception: for the purposes of readability, spaces may sometimes be omitted from math operators
	(`+`, `-`, `*`, `/`, `**`), but *never* from comparison operators (`=`, `==`, `<`, `>`).



## HTML Specifics
- Omit spaces immediately inside tags and inside attribute values. Comments are opposite.
	```html
	<li>no space immediately inside tags</li>
	<input value="no space immediately inside quotes"/>
	<!-- spaces immediately inside comment tags -->
	```
- Omit spaces before the slash in self-closing tags.
	```html
	<br/>
	<img alt="" src=""/>
	```
- Omit spaces around the equals sign in attributes.
	```html
	<input type="checkbox" disabled=""/>
	```
- Block-level elements always get their own line. Inline-level elements should not.
	```html
	<p>99% of the time, block-level elements get their own line.</p>
	<div>
		<p>Use line breaks and indentation within elements to separate blocks.</p>
		<p>Line length is kept around 75–90 chars.</p>
		<p>Line breaks within long passages
			of text content are allowed.</p>
	</div>
	<p>Inline elements<del> may</del><ins> should</ins> be written <em>in-line</em> with text.</p>
	<ul>
		<li><p>Here is an exception to the line-break rule:</p></li>
		<li><p>Line breaks may be omitted for only-child elements that take up one line.</p></li>
	</ul>
	```
- Do not put a line break in nested elements.
	```html
	<ul>
		<li><p>*Do not do this* if you must use
			a line break!</p></li>
		<li>
			<p>With line breaks, this is a better option:
				the paragraph gets its own line and is indented.</p>
		</li>
	</ul>
	```
- Do not put text nodes on their own line.
	```html
	<p>
		This is bad!!
		Do not do this!
		<br/>
		Text content does *not* count as a block element.
	</p>
	```



## CSS Specifics
- CSS selectors and properties usually each get their own line.
	```css
	.class1 > .child,
	.class2 + .child,
	.selector {
		margin: 0 0 1rem;
		line-height: 1.25;
	}
	```
- Line breaks may be omitted for parallel structures.
	```css
	.column-1 { width: 100%     ; margin-left:  0%     ; }
	.column-2 { width:  50%     ; margin-left: 50%     ; }
	.column-3 { width:  33.333% ; margin-left: 66.667% ; }
	.column-4 { width:  25%     ; margin-left: 75%     ; }
	```



## JS Specifics
- Put a space after control keywords, `function`, and `class`.
	```js
	if (!adopted && (adopted !== false)) console.error(new Error())
	for (let i = 0; i < children.length; i++) console.info(children[i])
	while (false) { neverRun(); }
	let voidify = function () {}
	let TestChamber = class { constructor() {} }
	```
- Omit spaces after function and method names, but not class names in class definitions.
	Omit spaces after function/method/class names when calling/constructing.
	```js
	function voidify() {}
	//              ^ no space
	voidify(42)
	class TestChamber {
	//               ^ space
		constructor(n) {}
		getNumber() {}
	}
	let chamber = new TestChamber(19)
	//                           ^ no space
	chamber.getNumber()
	```
- Put spaces around arrow function arrows and `async`.
	```js
	let expBin = (n) => { return 2 ** n }
	return [1, 2, 3].map((n) => 2 ** n)
	let voidifyAsync = async () => {}
	```
- Omit spaces directly inside curly braces in string template literals.
	```js
	`str${'ing temp'}late lit${eral()}`
	```
