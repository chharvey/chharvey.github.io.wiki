# Terminology
**View** — A set of functions rendering a data type as a string representing an HTML snippet (part of the DOM).
Most views are instance methods and belong to a class, but some views can be static on a global utility class if they have no class.

**Display** — A specific function with a specific set of parameters, returning a specific HTML output.

**Class#member()** — Notation used to denote an instance method `member()` of an instance of the `Class` class. A shorthand way of saying `Class.prototype.member()`.

**Class.MEMBER**, **Class.member**, or **Class.member()** — Static properties `MEMBER`, `member`, and `member()`, respectively, of the `Class` class.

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
   * @summary Render this person in HTML.
   * @description Displays: // [#1]
   * - `Person#view()` - default display
   * - `Person#view.cap()` - display the name with a capitalization option
   * @returns {Person.View} a function returning HTML output
   */
  get view() {
    let self = this // [#2]
    /**
     * @extends Function
     */
    Person.View = class extends Function { // #[3]
      /**
       * Default display. Takes no arguments.
       * Return a `<span>` element with this name.
       * @summary Call `Person#view()` to render this display.
       * @version STABLE
       * @returns {string} HTML output
       */
      constructor() {
        super(`return '<span>${self.name}</span>'`) // [#2] #[4]
      }
      /**
       * Return an `<h1>` element with this person’s name, optionally capitalized.
       * @summary Call `Person#view.cap()` to render this display.
       * @version STABLE
       * @param {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      cap(capitalize) {
        return (function () { // #[5]
          return `<h1>${(capitalized) ? this.name.toUpperCase() : this.name}</h1>` // #[2]
          // better:
          // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${this.name}</h1>`
        }).call(self)
      }
    }
    return new Person.View()
  }
}
```

### Test
```js
let chris = new Person('Chris')
chris.view // [Function: anonymous]
chris.view() // '<span>Chris</span>'
chris.view.cap(true) // '<h1>CHRIS</h1>'
chris.view.cap(false) // '<h1>Chris</h1>'
```

### Discussion
`Person#view` is a getter, meaning that to “call” it you’ll type `chris.view` in your code. ([Read more about getter functions on MDN.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)) However, even though it is a getter, it still returns a function. (Specifically, it returns an instance of the `Person.View` class, which extends `Function`.) So `chris.view` won’t do anything but return an uncalled function; thus you should call `chris.view()`, which returns a newly constructed function and calls it. The constructor serves as the default display, and by convention, default displays for all views should have zero parameters.

Being an instance of `Person.View`, this function also has instance methods (one called `cap`) which serve as displays. The constructor is the default display, and `Person#view.cap` is an alternative display. All non-default displays can take any number and type of arguments, which should be documented thoroughly.

### Footnotes
1. Each display, with a short description, is listed in the `Person#view` method jsdoc, for quick reference. Like a table of contents.
2. Inside our instance method `view()`, the `this` keyword refers to an instance of Person. We declare `let self = this` so that we can reference this person instance with `self` from within inner function definitions. Inside the `Person.View` class, if we used `this`, that would refer to the instance of that class, i.e., the function instance. So we use `self` to refer to the person instance.
3. The `Person#view()` method returns a new instance of `Person.View`, which extends `Function`, so every instance will itself also be a function, which can be called. In addition, we have defined instance methods such as `cap()`, properties of the function, which can be used to specify other displays.
4. The constructor function is called when a new instance of the view is created, and it should call the default display. Since `Person.View` extends `Function`, we send the body of the default display as a string to `super()`. Thus calling `chris.view()` really constructs `new Function(body_of_default_display)` and then immediately calls it.
5. For instance methods (not the constructor), use an IIFE (“immediately invoked function expression”) if you want to type the `this` keyword to make it clear to code readers that the display applies to a person. Note that inside the `Person.View` class, `this` refers to the instance of that class, not an instance of `Person`. So we must invoke the IIFE in the context of `self`.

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
   * @summary Render any data in HTML.
   * @description Displays:
   * - `Util.view(data).cap()` - display a person’s name with a capitalization option
   * @param   {*} data any data to render
   * @returns {Util.View} a function returning HTML output
   */
  static view(data) { // [#1]
    /**
     * @mixin Util.View
     */
    return {
      /**
       * Return a `<span>` element with a person’s name.
       * @summary Call `Util.view(data).person()` to render this display.
       * @version STABLE
       * @memberof Util.View
       * @returns {string} HTML output
       */
      person() {
        return `<span>${data.name}</span>` // [#2]
      },
      /**
       * Return an `<h1>` element with this person’s name, optionally capitalized.
       * @summary Call `my_person.view(data).cap()` to render this display.
       * @version STABLE
       * @memberof Util.View
       * @param   {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      cap(capitalize) {
        return `<h1>${(capitalized) ? data.name.toUpperCase() : data.name}</h1>` // [#2]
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
Util.view // [Function: view]
Util.view(chris) // { person: [Function: person], cap: [Function: cap] }
Util.view(chris).person() // '<span>Chris</span>'
Util.view(chris).cap(true) // '<h1>CHRIS</h1>'
Util.view(chris).cap(false) // '<h1>Chris</h1>'
```

### Discussion
In the examples above, `Person` is too small to be its own class. So instead of creating a whole class `Person` and constructing an instance `new Person('Chris')`, we just use a generic object `{name: 'Chris'}`. Now since the `Object` class doesn’t have a `Object#view` instance method (and `Object#toString` is not good enough), we use a static utility class and create a static method on it that takes our data as a parameter.

Instead of an instantiable class, `Util` is a static class (a.k.a “namespace”), used for globally-accessible fields and methods. `Util.view` is a static method containing displays that don’t belong in a data type. This view does not have a default display, so it’s significantly easier to code and understand. It returns a simple object literal, whose properties are functions. This object is a bit like a class with instance methods, except it has already been instantiated. Like a singleton.


### Footnotes
1. Note the change in function signature. This is a static method, and not a getter. It takes exactly one argument, of any type. There is no reference to `this` anywhere.
2. Inside the static displays, we use the param `data` instead of `this` or `self` to make it clear to code readers that we’re in a static function.
