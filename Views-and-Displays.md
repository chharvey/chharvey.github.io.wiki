# Terminology
**View** — A set of functions rendering a data type as an HTML string.
More technically: a function, taking optional arguments, returning a string representing an HTML snippet (part of the DOM). Most views are instance methods and belong to a class, but some views can be static on a global utility class if they have no class.

**Display** — A specific function with a specific set of parameters, returning a specific HTML output.

**Class#member()** — Notation used to denote an instance method `member()` of an instance of the `Class` class. A shorthand way of saying `Class.prototype.member()`.

**Class.MEMBER**, **Class.member**, or **Class.member()** — Static properties `MEMBER`, `member`, and `member()`, respectively, of the `Class` class.

# Code Templates

## Instance Method View

### Code
```js
/**
 * A person.
 * @module
 */
class Person {
  /**
   * Construct a new Person object.
   * @param {string} name the name of the person
   */
  constructor(name) {
    this.name = name
  }
  /**
   * Render this person in HTML.
   * Displays: // [#1]
   * - `Person#view()` - default display
   * - `Person#view.cap()` - display the name with a capitalization option
   * @returns {function(?):string} a function returning HTML output
   */
  get view() {
    let self = this // [#2]
    /**
     * Default display. Takes no arguments.
     * Return a <span> element with this name.
     * Call `Person#view()` to render this display.
     * @memberof Person.view
     * @returns {string} HTML output
     */
    function returned() {
      return (function () {
        return `<span>${this.name}</span>`
      }).call(self) // [#3]
    }
    /**
     * Return an <h1> element with this person’s name, optionally capitalized.
     * Call `Person#view.cap()` to render this display.
     * @memberof Person.view
     * @param {boolean} capitalize `true` if you want the output capitalized
     * @returns {string} HTML output
     */
    returned.cap = function (capitalize) {
      return (function () {
        return `<h1>${(capitalized) ? this.name.toUpperCase() : this.name}</h1>`
        // better:
        // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${this.name}</h1>`
      }).call(self) // [#4]
    }
    return returned // [#5]
  }
}
```

### Test
```js
let chris = new Person('Chris')
chris.view // returns an uncalled function
chris.view() // returns '<span>Chris</span>'
chris.view.cap(true) // returns '<h1>CHRIS</h1>'
chris.view.cap(false) // returns '<h1>Chris</h1>'
```

### Discussion
`Person#view()` is a getter, meaning that to “call” it you’ll type `chris.view` in your code. ([Read more about getter functions on MDN.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)) However, even though it is a getter, it still returns a function: the function named `returned`. So `chris.view` won’t do anything but return an uncalled function; thus you should call `chris.view()`, which calls the `returned` function, which is the default display. By convention, all default displays should have zero parameters.

Now here’s where it gets a little hacky. In Javascript, all things, even functions, are objects. This means you can define your own properties on it, and access them via accessor notation (`obj['prop']`) or via dot notation (`obj.prop`). We take advantage of this feature on functions, which makes the following code possible:

```js
function foo() { return `you called a function` }
foo.prop = function () { return `you called a property of a function` }
foo.name1 = function () { return this.name } // `this` refers to foo
foo.name2 = (() => this.name) // `this` refers to the containing scope

console.log(foo) // (some string representation of foo)
console.log(foo()) // 'you called a function'
console.log(foo.prop) // (some string representation of foo.prop)
console.log(foo.prop()) // 'you called a property of a function'
console.log(foo.name1()) // 'foo' (the `name` property of foo)
console.log(foo.name2()) // ??? (the `name` property of the global scope)
```

So if you want another display, you call a property of the getter `chris.view`, for example, `chris.view.cap(true)`. All non-default displays can take any number and type of arguments, which should be documented thoroughly.

### Footnotes
1. Each display, with a short description, is listed in the Person#view() method jsdoc, for quick reference. Like a table of contents.
2. Inside our instance method `view()`, the `this` keyword refers to an instance of Person. We use `let self = this` so that we can reference our instance with `self` from within inner function definitions. Remember that in Javascript, any keyword `this` from within function definitions refers to the thing calling the function, which is not necessarily our person instance.
3. Inside the function `returned()`, the `this` keyword refers to the global object, since `returned` hasn’t been declared on any object. `this.name` would be undefined, so when we call `returned`, we need to call it in the context of `self` (which is this person instance). That’s why we have an IFFE inside the `returned` function.
  Note that instead of using an IFFE called on `self`, we could have just done
  ```js
  function returned() { return `<span>${self.name}</span>` }
  ```
  however using the keyword `this` makes it more evident that we are referring to the Person object itself.
4. Inside the function `returned.cap()`, the `this` keyword actually refers to the function `returned` (not the global object), since `cap` has been declared as a property of `returned`. Still though, `this` doesn’t refer to our instance of Person, so we have to use another IFFE called on `self`.
5. The returned value of `Person#view()` is the `returned()` function, the default display. This function may have properties, each another function, which can be used to specify other displays.

## Static Method View

### Code
```js
/**
 * Utility class. Cannot be instantiated.
 * @module
 */
class Util {
  /** @private */ constructor() {}
  /**
   * Render any data in HTML.
   * Displays:
   * - `Util.view(data)()` - Error: no default display
   * - `Util.view(data).cap()` - display a person’s name with a capitalization option
   * @param {*} data any data to render
   * @returns {function(?):string} a function returning HTML output
   */
  static view(data) { // [#1]
    /**
     * @private
     * @throws {Error} if no display has been chosen
     */
    function returned() { throw new Error('Please select a display: `Util.view(data)[display](...args)`.') } // [#2]
    /**
     * Return a <span> element with a person’s name.
     * Call `Util.view(data).person()` to render this display.
     * @memberof Util.view
     * @returns {string} HTML output
     */
    returned.person = function () {
      return `<span>${data.name}</span>` // [#3]
    }
    /**
     * Return an <h1> element with this person’s name, optionally capitalized.
     * Call `my_person.view(data).cap()` to render this display.
     * @param {boolean} capitalize `true` if you want the output capitalized
     * @returns {string} HTML output
     */
    returned.cap = function (capitalize) {
      return `<h1>${(capitalized) ? data.name.toUpperCase() : data.name}</h1>`
      // better:
      // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${data.name}</h1>`
    }
    return returned
  }
}
```

### Test
```js
let chris = { name: 'Chris' }
Util.view(chris) // returns an uncalled function
Util.view(chris)() // throws an error!
Util.view(chris).person() // returns '<span>Chris</span>'
Util.view(chris).cap(true) // returns '<h1>CHRIS</h1>'
Util.view(chris).cap(false) // returns '<h1>Chris</h1>'
```

### Discussion
Util is a static utility class, used for globally-accessible variables and methods. `Util.view()` is a static method containing displays that don’t belong in a data type.

In the examples above, `Person` is too small to be its own class. So instead of creating a whole class `Person` and constructing an instance `new Person('Chris')`, we just use a generic object `{name: 'Chris'}`. Now since the `Object` class doesn’t have a `#view()` instance method (and `Object#toString()` is not good enough), we create a static method on `Util` that takes our data as a parameter.

### Footnotes
1. Note the change in function signature. This is a static method, and not a getter. It takes exactly one argument, of any type. There is no reference to `this` anywhere.
2. There should be no default static display, so this throws an error. You must select a display when calling a static view.
3. Inside the static displays, we don’t reference `this` anywhere to make it clear to code readers that we’re in a static function. Any references to the object being rendered should be `data`, the parameter of the static view.
  Note that we *could have* used an IFFE called on `data`, as we have done in instance methods:
  ```js
  returned.person = function () {
    return (function () {
      `<span>${this.name}</span>`
    }).call(data)
  }
  ```
  however using the keyword `this` is misleading because Util is a static class (it’s not instantiable).
