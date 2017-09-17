Method overloading refers to a feature in [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science)) that allows functions, methods, and/or constructors to act differently based on their parameters.

```js
function hue(h) {
  _HUE = h
}
function hue() {
  return _HUE
}
```

In the example above, the function `hue` can take one or zero arguments. If one argument is passed, the function will set the hue to that argument. If zero arguments are passed, the function will return the hue. In other words, **the function changes its behavior based on the number and type(s) given**.

In Javascript, it is not possible to declare a named function more than once. This is because the function is identified by only its name, as opposed to, for example, its name and number of parameters, as in Java. But even in Java, methods aren’t identified by their parameter types, so you cannot define two functions `hue(int h)` and `hue(double h)`, where the parameter may be an integer or double. Thus it is sometimes advantageous to check for type and number of arguments within the function definition.

This might be your first thought:

```js
function hue(h) {
  // bad example of method overloading!
  if (h) _HUE = h
  else   return _HUE
}
```

In method overloading, **we should assume that the correct number of parameter(s) are given and that they are of the right type**. Using `arguments.length`, `typeof`, `instanceof`, and other similar techniques makes this assumption clear. However, checking falsy values, such as in the example above, is not so clear. Even though the example above works just fine, I think the examples below have much clearer intentions.

```js
function hue(h) {
  // method overloading example: checking param number
  if (arguments.length >= 1) _HUE = h
  else                       return _HUE
}
```
```js
function hue(h) {
  // method overloading example: checking param type
  if (typeof h === 'number') _HUE = h
  else if (h instanceof Array && typeof h[0] === 'number') _HUE = h[0]
}
```

We are not assuming someone or something is passing incorrect parameters to the function—that would be the job of [parameter validation](https://github.com/chharvey/chharvey.github.io/wiki/Parameter-Validation). Method overloading is similar, but instead of *forcing* the parameters to have a certain form, we are merely *testing* to see if they do.

# Default Parameters
Sometimes methods are overloaded not because they behave differently, but because they behave the same but with *default parameters*. For example, let’s say that hue has a default parameter of `128`. So when `hue()` is called with zero parameters, rather than exhibiting a different behavior (by returning the hue), it keeps the same behavior by setting the hue, but this time with the default value of `128`.

```js
function hue(h) {
  if (arguments.length >= 1) _HUE = h
  else                       _HUE = 128
}
```

Now the executed statement (`_HUE =`) in each case is pretty simple, so copying and pasting it is not too difficult. However in more complex functions, there is a more elegant way to do this—**by calling the function recursively**.

```js
function hue(h) {
  if (arguments.length >= 1) {
    _HUE = h
    // add more as needed
  } else return hue(128)
}
```

This way we can change the executed statements in the `if` block and not have to make duplicate edits in the `else` block as well. Alternatively we can put the “add more as needed” statements below the `else` block.

```js
function hue(h) {
  if (arguments.length >= 1) _HUE = h
  else {
    return hue(128)
  }
  // add more as needed
}
```

**UPDATE**: Now in ECMAScript 6, we can use the default parameter syntax, which makes things much easier: we don’t need to check the number of arguments or call the function recursively.

```js
function hue(h = 128) {
  _HUE = h
  // add more as needed
}
```

# Class Methods & Constructors
Methods of classes (that use `this`), and constructor functions, when recursively called, should be done so in the correct calling context—the context of the object. Otherwise the function will modify the global scope when it’s called. Modifying the global scope is bad.
The example below is a method of the Color class, and refers to this.

```js
Color.prototype.hue = function hue(h) {
  if (arguments.length >= 1) this._HUE = h
  else                       return hue(128) // DO NOT DO THIS
}
```

When you call `hue(128)` recursively, without a calling context, it will set `this._HUE = 128`, where `this` is the global scope. That is very bad. In order to call `hue()` in the context of our object, we can either call `this.hue(128)`, or use the `Function.prototype.call` method.

```js
Color.prototype.hue = function hue(h) {
  if (arguments.length >= 1) this._HUE = h
  else                       return this.hue(128)
  // alternatively, use `return hue.call(this, 128)`
  // add more as needed
}
```

For constructors, you *must* use the `.call` method, because you can’t call the constructor of an object in its own calling context.

```js
function Color(h) {
  if (arguments.length >= 1) this._HUE = h
  else                       return Color.call(this, 128)
  // cannot use `this.Color(128)` because this.Color does not exist
  // add more as needed
}
```

Normally, constructors should not return anything at all—they should only modify `this`, which is the new object created when the `new` operator is invoked. But here we see a `return` statement, and that’s only because we want to skip any additional code after the argument counting. If you simply call `Color.call(this, 128)` (with no `return`), then the additional code, where the “add more as needed” appears, will run twice: once inside the recursive call (with 128 as the argument), and then again after that call is completed. We use `return` to skip the second round. Note that the `return` statement does **not return a new object**, as the statement `return new Color(128)` would. In fact, the only thing actually returned is `undefined`.

ES6 versions, with default parameters:

```js
function Color(h = 128) {
  this._HUE = h
}
```

Or if using a class:

```js
class Color {
  constructor(h = 128) {
    this._HUE = h
  }
}
```

A more intricate example is below. It is a constructor function, which normally has no return value, but notice how each recursive call **is returned anyway** so that the subsequent statements aren’t executed more than once. Of course, we do not type-check the the parameter; it is assumed to be an array, or not passed at all.

```js
function Color(arr) {
  if (arguments.length >= 1 && arr.length >= 3) {
    this._R = arr[0]
    this._G = arr[1]
    this._B = arr[2]
  } else if (arguments.length >= 1 && arr.length >= 1) {
    return Color.call(this, [ arr[0], arr[0], arr[0] ])
  } else if (arguments.length >= 1) {
    return Color.call(this, [128])
  } else /* if (arguments.length >= 0) */ {
    return Color.call(this, [])
  }
  // the rest of the statements should only be executed once
  this.hsv_val = Math.max(this._R, this._G, this._B)
  this.hsv_sat = someComplicatedFormula(this._R, this._G, this._B)
}
```

A less complicated approach than recursion is to “validate” the parameters, that is, set them to their default value if they’re not specified. Again, here we are blurring the line between method overloading and parameter validation. This approach is not as elegant, but it’s faster—the choice is a matter of personal preference.

```js
function hue(h) {
  if (arguments.length < 1) h = 128
  _HUE = h
  // add more as needed
}
function Color(arr) {
  if (arguments.length < 1 || arr.length < 1) {
    arr = [128, 128, 128]
  } else if (arr.length < 3) {
    arr[0] = arr[0]
    arr[1] = arr[0]
    arr[2] = arr[0]
  }
  this._R = arr[0]
  this._G = arr[1]
  this._B = arr[2]
  this.hsv_val = ...
  this.hsv_sat = ...
}
```

# Return Statements
Sometimes the `if` condition has a return statement.

```js
function hue(h) {
  if (arguments.length >= 1) {
    _HUE = h
    return _HUE
  } else return hue(128)
}
```

Once a function returns, it skips the rest of the code in the declaration. If the `if` block returns, then the code in the `else` block would be skipped anyway. And if the `if` block is skipped, then the `else` block would be executed. So in either case, there is no *apparent* need to have the “`else`” keyword.

```js
function hue(h) {
  if (arguments.length >= 1) {
    _HUE = h
    return _HUE
  }
  return hue(128) // not recommended
}
```

This is *not recommended*, though, because at first glance it looks like `return hue(128)` is executed regardless of the `if` block—it isn’t until you see the first return in the `if` block that you realize the second return might not be executed. For this reason, an option would be to comment out the “`else`” keyword.

```js
function hue(h) {
  if (arguments.length >= 1) {
    _HUE = h
    return _HUE
  } /* else */ return hue(128) // be very careful here
}
```

Still, we need to be careful. In case the `return` statement is removed from the `if` block, we would need to put the “`else`” back in. It is my personal practice to keep the “`else`”, even if it’s not necessary. Or you could move the executed statements to the body.

```js
function hue(h) {
  if (arguments.length >= 1) {
    ;
  } else return hue(128)
  _HUE = h
  return _HUE
}
```

ES6 version, with default parameters:

```js
function hue(h = 128) {
  _HUE = h
  return _HUE
}
```
