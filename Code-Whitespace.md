# Coding Style Guide



## Formatting
This section covers presentational coding style.


### Whitespace

#### General
- *Tip*: Turn on whitespace rendering in your code editor.
- Never leave trailing whitespace at the end of a line.
- Always leave a single trailing line break at the end of a file.
- Always use LF line endings; never use CRLF.
- Commit whitespace and/or formatting changes separately from any functional changes.

#### Line Breaks
- *Tip*: Turn off soft-wrap in your code editor.
- Keep all lines of code at a maximum of 80–100 characters.
- Use line breaks to separate statements. It should be rare to have several statements on the same line.
- Use line breaks consistently with arrays, argument lists, object literals, etc.
	- Matching delimiters (parentheses/brackets/braces) must be consistent:
		if one has a line break, the other should as well.
	- Matching delimiters must always be on the same level of indentation.
	- If there is a line break within any single item, put line breaks on the delimiters of the list
		and also between all the items in the list.
- Use blank lines (a line with only `\n` as its contents) only to separate code structures and improve readability. Generally,
	- Do not use any blank lines to separate statements within a code block.
		If you find yourself needing blank lines, it’s probably better to split up the block into separate pieces.
	- Use 1 blank line to separate records within a structure/group.
	- Use 2 blank lines to separate strucures/groups.
	- Using 3 blank lines is typically unnecessary. Use with discretion.
	- 4 or more blank lines should never appear in a single file. Split the file into smaller files instead.

##### Writing Prose
- Hard-wrap long lines of prose text (e.g. in markup, template literals, etc.).
- When hard-wrapping text within the same structure (e.g. paragraph), use a hanging indent.
- Where possible, insert line breaks between sentences, phrases, clauses, etc.,
	and not in the middle of them.
- Never follow a one- or two-letter word with a line break.
	Line breaks may follow three-letter words, but only rarely.

#### Indentation
- Use tab characters (`\t`) for all indentation *(see Aside below)*.
- Use exactly 1 tab per indentation level. Use tabs for indentation only (not for any other reason).
- Never proceed a sequence of tabs with any character other than a new line.
- Indentation should be logical, not presentational.
	Only indent a line of code if it is logically a smaller part of the containing item.
- When hard-wrapping prose text, use a hanging indent. Do not use hanging indent for code structures.

*Aside: For indentation, tabs are more accessible and semantic than spaces.
Users with different visual preferences can use CSS or editor settings to adjust the width of the tab character,
and future machines could understand the tab as an indentation level,
where that matters (e.g., in whitespace-sensitive coding languages).*

#### Vertical Alignment
- Several lines of code may be vertically aligned if they are within the same level of indentation,
	and if the code on those lines is similar or parallel.
- Use spaces for vertical alignment. Spaces instead of tabs will keep the pieces vertically aligned,
	regardless of tab size setting.
- A sequence of tabs may be followed by a sequence of spaces,
	but only if the tabs represent indentation levels while the spaces represent vertical alignment.
	```js
	// in this sample code, `⇥` represents a tab and `·` represents a space.
	if (true) {
	⇥   var x = 1,
	⇥   ····y = 2;
	}
	```
	However, this is rarely ever warrented; instead, line breaks and further indentation should be used.
	```js
	if (true) {
	⇥   var
	⇥   ⇥   x = 1,
	⇥   ⇥   y = 2
	⇥   ;
	}
	```
	Sometimes, though, it cannot be avoided.
	```css
	.selector {
	⇥   -webkit-transform: translate(100px) rotate(20deg);
	⇥   ···-moz-transform: translate(100px) rotate(20deg);
	⇥   ········transform: translate(100px) rotate(20deg);
	}
	```


### Delimiters and Brace Style

#### Separator Delimiters
- Always use semicolons at the end of:
	- expression-statements
	- variable and type declarations
	- `return` and `throw` statements
	- `import` and `export` declarations
- If permitted, never use semicolons at the end of:
	- `if` statements
	- `for` and `while` loops
	- `class` and `function` declarations
- Always use trailing commas (where allowed) in these structures if multiline:
	arrays, objects, destructuring, function parameters, function arguments.
	Do not use trailing commas in said structures if single-line.
- Always follow commas, colons, and semicolons with a space, unless at the end of a line or string.
	```js
	console.log(`<span style="background-color: white; color: black;">exception</span>`);
	new Function('a', 'b', `return a + b;`);
	```
- Never precede commas, colons, and semicolons with spaces.
	```js
	const obj = {
		one:   1,
		two:   2,
		three: 3,
		//     ^ align values, but not colons
	}
	const arr = [
		[one,   two,   three],
		[four,  five,  six],
		[seven, eight, nine],
		//      ^      ^ align items, but not commas
	]
	const json = [
		{ "name": "twitter",  "url": "//twitter.com/god",     "text": "Follow God on Twitter" },
		{ "name": "google",   "url": "//plus.google.com/god", "text": "Follow God on Google+" },
		{ "name": "facebook", "url": "//facebook.com/god",    "text": "Like God on Facebook" },
		{ "name": "linkedin", "url": "//linkedin.com/god",    "text": "Connect with God on LinkedIn" },
		{ "name": "youtube",  "url": "//youtube.com/god",     "text": "Watch God on YouTube" },
		//                    ^ align properties, but not commas
	];
	const styles = `
		.column-1 { width: 100%;     margin-left:  0%; }
		.column-2 { width:  50%;     margin-left: 50%; }
		.column-3 { width:  33.333%; margin-left: 66.667%; }
		.column-4 { width:  25%;     margin-left: 75%; }
		/*                           ^ align properties, but not semicolons */
	`;
	```

#### Grouping Delimiters
- Place the opening brace after a space on the same line as the header.
	For `if-else` blocks and `do-while` blocks, combine the `else` and `while` with the previous closing brace.
	```js
	if (foo) {
		bar();
	} else {
		qux();
	}
	do {
		foo();
	} while (bar);
	```
- Always pad braces of single-line, non-empty code blocks. (Do not pad empty code blocks `{}`.)
	```js
	if (foo) { bar(); } else { qux(); }
	const voidify1 = () => { return; };
	const voidify2 = () => {};
	```
- Always use braces for `if` and `for` statements, even if single-line.
	```js
	for (let i = 0; i < 10; i++) { foo(); }
	```
- Always pad template interpolation.
	```js
	console.log(`str${ 'ing' + temp }late lit${ eral() }`);
	console.log(`<h1>Hello, {{ name }}!</h1>`);
	```
- Never pad the delimiters of a single-line array, object literal, destructure, import,
	function parameter list, function call, or parenthesized expression.
	```js
	import {foo, bar} from 'foo';
	let {alpha, bravo} = {alpha: 'a', bravo: 'b'};
	let [charlie, delta] = ['c', 'd'];
	const arr = [1, 2, 3];
	const nullify = (x, y, ...z) => (console.log(x, y, ...z), null);
	nullify(1, 2, (3 + 0));
	```
- Always pad the keywords `if`, `while`, `function`, `class`, `async`, and `await`.
	Never pad the name of a function or class.
	Exception: Put a space after the class name in a class definition.
	```js
	while (foo) {}
	const gem = function () {};
	const diz = async () => {};
	const Qux = class {};
	const qux = new Qux();
	const b = bar();
	const a = await (gem() || diz());

	function bar() {}
	//          ^ no space
	class Diz {}
	//       ^ space
	const Gem = class Gem {};
	//                   ^ space
	```


### Punctuators
- Always pad binary and ternary operators. Never pad unary operators or spread/rest syntax.
	```js
	if (!adopted && adopted !== false) { throw new Error(); }
	var arr0 = (adopted) ? [1, 2, 3] : [4, 5, 6];
	for (let i = 0; i <= arr0.length - 1; i++) {}
	let x = -i + 1;
	function nullify(x, y, ...z) { return null; }
	nullify(1, 2, ...[3, 4, 5]);
	```
- Always pad fat arrows.
	```js
	const expBin = (n) => { return 2 ** n }
	return [1, 2, 3].map((n) => 2 ** n)
	```
- Always enclose arrow function parameters in parentheses.



## HTML Specifics
This section is specific to HTML and other related languages.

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
