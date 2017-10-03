# Terminology
**View** — A set of functions rendering a data type as a string representing an HTML snippet (part of the DOM).
Most views are instance methods and belong to a class, but some views can be static on a global utility class if they have no class.

**Display** — A specific function with a specific set of parameters, returning a specific HTML output.

# Code Templates

## Instance Method View

### Code
```js
/**
 * A person.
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
   * @summary Render this person in HTML. // [#1]
   * @type {Person.View}
   */
  get view() {
    let self = this // [#3]
    /**
     * @summary A set of functions returning HTML output. // [#1]
     * @description Available displays:
     * - `Person#view.default()` - default display
     * - `Person#view.cap()` - display the name with a capitalization option
     * @namespace Person.View
     * @type {!Object<function(?):string>}
     */
    return {
      /**
       * Default display. Takes no arguments. // [#2]
       * Return a `<span>` element with this name.
       * @summary Call `Person#view.default()` to render this display.
       * @memberof Person.View
       * @version STABLE
       * @returns {string} HTML output
       */
      default() {
        return (function () {
          return `<span>${this.name}</span>`
        }).call(self) // #[3]
      },
      /**
       * Return an `<h1>` element with this person’s name, optionally capitalized. // [#2]
       * @summary Call `Person#view.cap()` to render this display.
       * @memberof Person.View
       * @version STABLE
       * @param   {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      cap(capitalize) {
        return (function () {
          return `<h1>${(capitalized) ? this.name.toUpperCase() : this.name}</h1>`
          // better:
          // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${this.name}</h1>`
        }).call(self) // #[3]
      },
    }
  }

  /**
   * @summary Render the default display.
   * @description Shortcut for `this.view.default()`.
   * @type {string}
   * @throws {ReferenceError} if default display has not been defined
   */
  get display() {
    try {
      return this.view.default() // [#4]
    } catch (e) {
      throw new ReferenceError('Person#view.default has not been defined.')
    }
  }
}
```

### Test
```js
let chris = new Person('Chris')
chris.view.default() // '<span>Chris</span>'
chris.view.cap(true) // '<h1>CHRIS</h1>'
chris.view.cap(false) // '<h1>Chris</h1>'
chris.display() // '<span>Chris</span>'
```

### Discussion
`Person#view` is a getter, meaning that to “call” it you’ll type `chris.view` in your code. ([Read more about getter functions on MDN.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get))
The getter returns an object literal (the “view”) with function values. These functions are called “displays”, and they must each return a single string. There *must* be one default display (called `default`), and it must take zero parameters. All non-default displays can take any number and type of parameters, which should be documented thoroughly.

In the example above, there are two displays: `default` and `cap`. By design, `Person#view.default` takes zero parameters and returns a string. `Person#view.cap` is an alternative display that takes one parameter.

In addition to the `#view` getter method, this class also has a `#display` getter method, which is simply a shortcut for `Person#view.default`.

### Footnotes
1. The description of the `#view` getter should be short and indicate the type: a virtual type called `Person.View`. (Virtual types are for documentation only, and `Person.View` serves solely to group the displays in the docs.) In addition to documenting `Person#view`, you should also document the return value (the object literal) as the `Person.View` namespace. In this documentation, list each display with a short description for quick reference. Like a table of contents.
2. Document each display thoroughly. The `@summary` should tell users how to call the display, and the `@description` should describe the markup returned. Also include `@memberof` because JSDoc doesn’t recognize children of return statements.
3. Inside our instance method `#view`, the `this` keyword refers to an instance of `Person`. However, from within the inner function definitions, `this` would refer to the object literal. Therefore we declare `let self = this` so that we can reference this person instance from inside the object literal, and for each display we wrap the returned value with an IIFE (“immediately invoked function expression”), called in the context of `self`.
4. If `Person#view.default` is undefined, attempting to call it will throw an error. Instead of an unhelpful “undefined is not a function”, we catch it and instead throw a more descriptive error.

## Static Method View

### Code
```js
/**
 * Utility class. Cannot be instantiated.
 * @namespace
 */
class Util {
  /** @private */ constructor() {}
  /**
   * @summary Render any data in HTML. // [#2]
   * @param   {*} data any data to render
   * @returns {Util.View} a function returning HTML output
   */
  static view(data) { // [#1]
    /**
     * @summary A set of functions returning HTML output. // #[2]
     * @description Available displays:
     * - `Util.view(data).cap()` - display a person’s name with a capitalization option
     * @namespace Util.View
     * @type {!Object<function(?):string>}
     */
    return {
      /**
       * Return a `<span>` element with a person’s name. // #[3]
       * @summary Call `Util.view(data).person()` to render this display.
       * @memberof Util.View
       * @version STABLE
       * @returns {string} HTML output
       */
      person() {
        return `<span>${data.name}</span>` // [#4]
      },
      /**
       * Return an `<h1>` element with a person’s name, optionally capitalized. // #[3]
       * @summary Call `Util.view(data).cap()` to render this display.
       * @memberof Util.View
       * @version STABLE
       * @param   {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      cap(capitalize) {
        return `<h1>${(capitalized) ? data.name.toUpperCase() : data.name}</h1>` // [#4]
        // better:
        // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${data.name}</h1>`
      },
    }
  }
}
```

### Test
```js
let chris = { name: 'Chris' }
Util.view(chris) // { person: [Function: person], cap: [Function: cap] }
Util.view(chris).person() // '<span>Chris</span>'
Util.view(chris).cap(true) // '<h1>CHRIS</h1>'
Util.view(chris).cap(false) // '<h1>Chris</h1>'
```

### Discussion
In the examples above, `Person` is too small to be its own class. So instead of creating a whole class `Person` and constructing an instance `new Person('Chris')`, we just use a generic object `{name: 'Chris'}`. Now since the `Object` class doesn’t have a `Object#view` instance method (and `Object#toString` is not good enough), we use a static utility class and create a static method on it that takes our data as a parameter.

Instead of an instantiable class, `Util` is a static class (a.k.a “namespace”), used for globally-accessible fields and methods. `Util.view` is a static method containing displays that don’t belong in a data type. Like `Person#view`, `Util.view` returns a simple object literal with function values. This view differs in that it does not have a default display.

### Footnotes
1. Note the change in function signature. This is a static method, and not a getter. It takes exactly one argument, of any type. There is no reference to `this` anywhere.
2. Document the param type and virtual return type of the `Util.view` method. Then as in `Person#view`, describe the returned object literal as a namespace with a list of available displays.
3. As in `Person#view`, document each display thoroughly, using `@summary` to tell users how to call it, and `@memberof` to tell JSDoc who its parent is.
4. Inside the static displays, we use the param `data` instead of `this` or `self` to make it clear to code readers that we’re in a static function.
