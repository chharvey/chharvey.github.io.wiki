Parameter validation is the process, within a function, of ensuring that arguments passed to that function are of the correct type and format. Usually, parameter validation is only necessary in “loosely-typed” programming languages and/or languages without compilers. Stricter languages don’t usually require parameter validation because they’ll fail to compile if an argument passed to a function doesn’t meet its requirements.

```js
private function hsl(h, s, l) {
  // <!-- parameter validation
  h = Math.min(Math.max(0, h), 360)
  s = Math.min(Math.max(0, s), 1)
  l = Math.min(Math.max(0, l), 1)
  // end parameter validation -->
  // ...
}
public function saturate(h, s, l, p) {
  return hsl(h, (s+p), l)
}
```

Don’t validate parameters unless absolutely necessary, i.e., if the type checking is not possible. The most common case of this is when you expect other users to call the function, thus you have no control over the arguments they pass. In most cases, instead of validating parameters, **you should assume the arguments passed, if any, are of the correct type**. Because you wrote good documentation. And you expect users to read it and follow it.

The private function `hsl` above accepts parameters that have certain constraints. In the function declaration, the first 3 statements validate the given parameters, ensuring the arguments meet the requirements.

Instead of validating parameters in `hsl` after they are passed, we should be proactive and validate them *before* they are passed to `hsl`, that is, when we call the function.

```js
private function hsl(h, s, l) {
  // ...
}
public function saturate(h, s, l, p) {
  // <!-- this is *not* parameter validation
  var newsat = Math.min(Math.max(0, s+p), 1) // bounds (s+p) between 0 and 1
  // -->
  return hsl(h, newsat, l)
}
```

Rather than defining `hsl` with parameter validation in its declaration, we “validate” the argument before it is even passed. Then when `newsat` is passed, we are assured it is constrained properly.

Because `hsl` is a private function, the only time it’s called is in our own code, and we have complete control of any arguments passed to it. As such, we don’t need to validate its parameters. However, parameter validation *is* helpful in public functions: since they can be called anywhere, we can’t always enforce correct argument passing.

Since `saturate` is a public function, we must ensure that the parameters are constrained properly. So in this case, we *do* need parameter validation, but in `saturate` rather than in `hsl` as previously shown. Our final code looks like this:

```js
private function hsl(h, s, l) {
  // ...
}
public function saturate(h, s, l, p) {
  // <!-- parameter validation
  h          = Math.min(Math.max(0, h), 360)
  var newsat = Math.min(Math.max(0, s+p), 1)
  l          = Math.min(Math.max(0, l), 1)
  // end parameter validation -->
  return hsl(h, newsat, l)
}
```

# Documentation and Error-Throwing
Parameter validation is very useful, but it can mislead users into believing their code “works” even when they give incorrect inputs. In the example above, the function would still run if the user gave a hue of more than 360. (Incidentally, a better validation would be to set `h = h % 360` instead of capping it at 360, so a user can give 540 and receive cyan as expected, instead of red.)

Instead of validating parameters, one opinion is to leave them unvalidated, but throw a useful error message when the requirements aren’t met. And the requirements should be well-documented. This way, the user receives an error if they give an incorrect argument.

```js
/**
 * Return a new color with a given hue, saturation, and luminosity.
 * @param  {number} h hue
 * @param  {number} s saturation
 * @param  {number} l luminosity
 * @return {Array<number>} an array of RGB values
 */
private function hsl(h, s, l) {
  // ...
  return [r, g, b]
}
/**
 * Saturate a color with a certain percentage.
 * @param  {number} h hue (between 0 and 360)
 * @param  {number} s saturation (between 0 and 1)
 * @param  {number} l luminosity (between 0 and 1)
 * @param  {number} p percentage by which to increase saturation (decimal between 0 and 1)
 * @return {Array<number>} an array of RGB values of the new color
 */
public function saturate(h, s, l, p) {
  // <!-- parameter validation
  if (h < 0 || 360 < h) throw new Error('Hue should be between 0 and 360.')
  if (s < 0 ||   1 < s) throw new Error('Saturation should be between 0 and 1.')
  if (l < 0 ||   1 < l) throw new Error('Luminosity should be between 0 and 1.')
  if (p < 0 ||   1 < p) throw new Error('Percentage should be between 0 and 1.')
  var newsat = Math.min(Math.max(0, s+p), 1)
  // end parameter validation -->
  return hsl(h, newsat, l)
}
```
