# Pure vs. Impure
An **impure** function causes semantically observable side-effects, such as modifying a global object or a parameter passed by reference. A **pure** function is a function that is not impure.

```js
function radiiToAreas_impure(radii) {
  for (let n = 0; n < radii.length; n++) {
    radii[n] = Math.PI * radii[n] * radii[n]
  }
  return radii
}
function radiiToAreas_pure(radii) {
  return radii.map(function(r) { return Math.PI * r * r })
}

```

The function `radiiToAreas_impure` takes an array argument, mutates it, and then returns the result. If the argument were previously accessible, then accessing it again would yield a different result. Dissimilarly, the pure function `radiiToAreas_pure` returns a new array, which is given by `Array.prototype.map`, and the argument remains unmodified. Whether pure or impure, both these examples are *stateful*, having access to the global variable `Math.PI`.

# Stateful vs. Stateless
A **stateful** function has memories of the past or uses global variables in its statements. A **stateless** function has no knowledge of the past or global variables. Stateless functions are usually *deterministic* (see below).

```js
var count = 0
function counter_stateful() {
  return ++count
}
function counter_stateless(c) {
  return ++c
}
```

The function `counter_stateful` has access to the global variable `count`. In addition, it mutates the variable, hence it is impure. However, not all stateful functions are impure: if the statement inside the function definition were “`return count+1`”, then the function would still be stateful but pure (albeit a very bad counting function).

The function `counter_stateless` is also impure, modifying a parameter, however it has no access to global variables, so it is stateless. It could just as well be pure if the function definition were “`return c+1`”.

# Deterministic vs. Nondeterministic
Deterministic functions embody the essence of the mathematical definition of a function: that for every given input, there exists exactly one unique output, which never changes. A **deterministic** function will return the same exact result every time it is called. A **nondeterministic** function may return a different result depending on previous transactions. Usually, nondeterministic functions are *stateful*, but they can be *stateless* if (pseudo-)randomness is involved.

```js
function multiply(n, m) {
  return n * m
}
multiply(2,3) // 6
multiply(2,3) // 6
multiply(2,3) // 6
function multiplyByRandom(n, random) {
  return n * random
}
multiplyByRandom(2, Math.random()) // 0.63804
multiplyByRandom(2, Math.random()) // 0.97757
multiplyByRandom(2, Math.random()) // 1.63764
```

The function `multiply` is deterministic because it returns the same result every time it’s called with the same arguments. A function is deterministic only if its arguments are immutable, e.g., primitive types. When the arguments of a function are mutable types, e.g., objects, then the function cannot be deterministic, because it’s possible to call it again with the same arguments and obtain a different result. The same can be said about functions taking function parameters. If a nondeterministic function, e.g., `Math.random()`, can be passed as an argument to `multiplyByRandom`, then that function is nondeterministic.

# Recursive vs. Explicit
A **recursive** function eventually calls itself. If it is **self-recursive**, it calls itself directly in the body. Two or more functions can be **mutually recursive** if they call each other in a closed loop (e.g., A calls B, which calls C, which calls A). An **explicit** function is not recursive. Explicit functions may call other functions, and those functions may even be recursive, but you will never get back to the original function (e.g., A calls B, which calls C, which calls B).

```js
function fibonacci_recursive(n) {
  if (n < 0) return NaN
  if (n === 0) return 1
  return n * fibbonacci_recursive(n-1)
}
function fibonacci_explicit(n) {
  if (n < 0) return NaN
  if (n === 0) return 1
  let result = 1
  for (let i = 1; i <= n; i++) {
    result *= i
  }
  return result
}
function fibInc(n) {
  return 1 + fibonacci_recursive(n)
}
```

Here, `fibonacci_recursive` is only recursive, as it calls only itself. `fibonacci_explicit` is explicit: it calls no other functions. The function `fibInc` is also explicit, even though it calls another (recursive) function, because you never eventually get back to calling `fibInc` again.

```js
function isEven(n) {
  if (n === 0) return true
  if (n < 0) return isEven(-n)
  return isOdd(n-1)
}
function isOdd(n) {
  if (n === 0) return false
  if (n < 0) return isOdd(-n)
  return isEven(n-1)
}
```

Both `isEven` and `isOdd` are self-recursive, because they each call themselves (given a negative input), but furthermore they are also mutually recursive because they call each other.

Recursive functions are fragile. If you are not careful, you risk causing an infinite loop. When writing recursive functions, take extra caution in ensuring a base case—that is, a statement that will somehow always be reached and will exit the function. (In all the recursive functions above, the base case happens when `n` is zero.)
