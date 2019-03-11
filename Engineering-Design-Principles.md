## Utility

### Priority of Constituencies

> Users > Stakeholders > Editors > Developers > Theoretical Purity

In case of conflict, the costs to the website users/readers should be given more weight than that
of the project stakeholders & project manager, which in turn should be weighed more than that
of the editors/content strategists, and in turn more than the developers.
Only until after all costs have been weighed should consideration be given to proposals
for theoretical reasons alone.

### Solve Real Problems

Development time and resources should be spent on solving problems faced by readers, users, and editors,
before being spent on solving problems of abstract nature.
Pragmatic issues should be given a higher priority than idealistic issues.

## Robustness

### Consistency

All code should look like a single person typed it, no matter how many people contribute.

All developers should adhere to the same syntax conventions, build tools, and environments.
Someone looking at a project should be able to infer it was created by one person.

### Separation of Concerns

Use tools for what they are specialized to do.

- https://en.wikipedia.org/wiki/Separation_of_concerns
- https://en.wikipedia.org/wiki/Single_responsibility_principle

### Standards Over Convention

Defer to the official standards over community best practices.

If the standards say “don’t use unsemantic classes”, then don’t use unsemantic classes.
Even if all the cool kids are doing it.

The standards have been tried and tested over decades of refinement and evolution.
Don’t be quick to jump on board with the newest trend.

### Abstraction Rule of Three

Abstraction is only efficient if it happens more than twice.

If a pattern or process happens fewer than 3 times, it is easier to simply duplicate the code/process
instead of providing a longer-lasting solution. The effort involved in constructing a
<abbr title="Don’t Repeat Yourself">DRY</abbr> (Don’t Repeat Yourself) solution is only worth it
if the pattern/process happens 3 or more times or in 3 or more places.

- https://en.wikipedia.org/wiki/Abstraction_principle_(computer_programming)</li>
- https://en.wikipedia.org/wiki/Single_source_of_truth</li>

### Avoid Needless Complexity

The simplest solution is preferred over a more complex one.

This may seem like a truism, but it’s not always the case.
This principle is related to the [Abstraction Principle](#abstraction-rule-three):
it might be tempting to develop an abstract, more complex solution because we anticipate
a need for it in the future. However, we should resist that temptation in the interest of saving
time and resources in the present. The preferred approach is to develop only what is absolutely necessary,
and then revisit abstracting it later if there is a need.

## Compatibility

### Progressive Enhancement

Design for the lowest common denominator, and then add enhancing features for newer agents.

In this example, the hero image has a height of `300px` for everyone (that supports css),
but for new browsers, the height is overridden to `100vh`. Browsers that don’t know how to read the
`vh` unit will simply ignore that line in the code, without crashing.
Different browsers won’t have the same exact experience, but no experience is lesser than the other.

```css
.hero {
	height: 300px;
	height: 100vh; /* enhancement */
}
```

### Graceful Degradation

Provide fallbacks for features that are not supported everywhere.

This example uses bleeding-edge JS to open a mobile menu. But for browsers that don’t support the latest JS,
a legacy JS solution is provided. Additionally, the `<noscript>` element provides an HTML fallback
for users with JS disabled or blocked. The fallback is a link to the sitemap with all the menu items available.

```html
<button type="button">menu</button>
<nav> <h1>Mobile Menu</h1> <ol><!-- menu --></ol> </nav>
<script>
try {
	// new JS (ES6+ and jQuery)
	$('button').click(() => {
		$('nav').toggleClass('open')
	})
} catch (err) {
	// fallback JS
	// replace the button with the sitemap link
	document.querySelector('button').replaceWith(
		document.querySelector('noscript > a[href="#sitemap"]')
	)
}
</script>
<noscript> <a href="#sitemap">Sitemap</a> </noscript>
```

## Interoperability

### Postel’s Law

Be liberal in what you accept and conservative in what you send.

This code finds all common factors of two numbers.
Even though the inputs *should* be numbers, it *expects* anything, including strings.
And even though there *should* be two inputs, the 2nd input has a default value in case it’s missing.
And the function always returns an array, even if the inputs are invalid.

```ts
commonFactors(x: any, y: any = x): Array<number> {
	factors: Array<number> = []
	/* do some work, handling errors if necessary */
	return factors
}
```

- https://en.wikipedia.org/wiki/Robustness_principle

### Defense in Depth

Provide a multi-layered approach to security protections and error handling.
Do not rely only on one part of a system.

- https://en.wikipedia.org/wiki/Defense_in_depth_(computing)
