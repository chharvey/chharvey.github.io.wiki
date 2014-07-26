**This document describes guidelines for writing good CSS with a true object-oriented programming (OOP) point of view. For more information, read up on [Less CSS](http://lesscss.org), Sass, and [Nicole Sullivan's OOCSS open-source project](https://github.com/stubbornella/oocss).**


# The Original Intent of HTML Classes

Classes were [originally] meant to group **semantically similar** elements together. For example, all elements that represent warnings on a page could be instances of the `.warning` class. A side effect of similar elements belonging to one class is that they can all be styled the same way with CSS.

Now with the development of Object-Oriented CSS, we have learned to take advantage of classes and use them for many different reasons. Such a diverse use of one specific feature of HTML has grown so large it has become an epidemic.

## &ldquo;Classes&rdquo; of Classes

There is a clear case of &ldquo;classitis&rdquo; in the Web-developing world. Before you object, hear me out! My definition of classitis refers not to the overuse of classes&mdash;I believe there can never be too many classes present in an HTML document&mdash;but to the fact that we are using classes for *everything*. We need to seriously look at how and why we are using classes, what kinds of &ldquo;classifications&rdquo; into which we can organize them, and maybe provide some alternative methods and/or conventions for implementing semantics and style. I even go insofar as to suggest ammendments to the CSS specification. After all, [we are using a very old technology to achieve very new things].

The following sections describe a sample of ways that classes are currently being used in CSS.




### Presentational

**Presentational classnames describe the properties that define the class.** Examples include `.big`, `.margin-top-24`, `.list-inline`, and `.grid-50-left`.

There are some cases in which having these classes available in CSS is helpful. In short, they provide abstraction. Classes such as `.margin-top-24` and `.list-inline` can be used as a mechanism for site-wide consistency, and can save developers the hassle of having to repeat the same lines of code over and over again. For example, redefining the same top margin on multiple elements is not only tedious but also error prone. The developer has to remember the number of pixels, code is repeated, and upkeep is expensive. These classes provide an easy and scalable solution. Another case of this is using a grid system. A class such as `.grid-50-left` is *very* presentational but necessary for DRY code.

There are two types of presentational classes. The first type is a class used to abstract a repeating pattern, such as `.margin-top-24`. This class is used on things that need to have the same top margin. It can be used on probably any block Element. The second type is a class that represents an actual physical object on the page, like `.grid-50-left`. This is an Element in HTML, probably a `div` or what not.

These classes are technically indistinguishable&mdash;like any CSS class, they have a given set of properties and thus aren't differentiated by browsers&mdash;however, they are actually used for different purposes. We must make the distinction clear to provide a starting point for the cure of classitis.

The former type, so-called utility classes, tools, components, etc., don't really represent &ldquo;objects&rdquo; in the sense of Object-Oriented Programming. They're just a collection of properties that are used many times within a site.


We'll call the latter type


Presentational classes, whether the first type or the second, should *not* be accessible to the HTML. There are a number of reasons why:

- HTML describes content, not presentation. Technically, classes are in the HTML. It is an HTML attribute, and thus adding a value to the `class` attribute of an Element should have *some* semantic meaning. The classname `.boldred` for example does not add any semantic value to the HTML. An ideal alternative would be to use `.warning` (or something similar) and then have the `.warning` class use the properties defined in `.boldred` in some way. More on that later.
- **The Theoretical Redesign Future.** If you wanted to change the properties of the `.boldred` class, say, make it italic instead of bold, now you have to deal with an awkward classname, or you have to change the classname from `class="boldred"` to `class="italicred"` everywhere in the HTML. Sure, a search-and-replace tool would be useful, but you shouldn't have to put yourself through all that trouble. On the other hand, you are free to change `font-weight: bold;` to `font-style: italic;` in the definition of `.warning` easily without dealing with a classname that doesn't match its definition.

The point is not to say that `.boldred` *shouldn't* be a classname. It very well can be! In fact, if a lot of elements use the properties of this class, you *should* make `.boldred` a class, so you can use it as a tool to abstract a repeating pattern as mentioned above. The point *is*, however, to say that this class should not be available to HTML Elements. Continue reading for a discussion on how to do this.

### Semantic

&ldquo;Semantic&rdquo; classnames aren't really semantic (they don't actually *convey* actual meaning to the HTML.) Rather, they are *named* semantically because they describe the meaning of the component and/or its contents. Examples include `.pacingtable`, `.answer`, `.optional`, and `.success`.

These are good classes to have because they mark up HTML elements with data describing what they mean. For example, take the Element `p.success`. There are two semantic things going on here: first, the `<p>` tag describes what the Element *is*, but second, the `"success"` class describes what the element *means*: it is some sort of indication of success, such as the completion of an upload. Of course, only the first of these is actually meaningful to a browser, but that is not to say that the classname doesn't add any semantic value for the benefit of developers. The bottom line, semantic classnames *should* be accessible to the HTML.






There are a few solutions to this usage. The first solution is to use a mixin. A mixin in its general definition allows the developer to reuse lines of code without having to write them over and over again. It's basically a glorified copy-and-paste. Mixins are available in CSS pre-processors such as Less and Sass, and using a mixin instead of a class will hide the mixin block from the CSS output. That means the name can't be used in HTML, which is good.

Although mixins make life easier for the developer, the problem is that the compiled CSS is still not DRY. The properties are still being written over and over again (this time by the compiler instead of the developer), which creates bloat in the CSS properties. This means a lot of work for the browser, a lot of bytes to download, etc. Imagine having a mixin with 10 CSS rules. If hundreds of other classes are using this mixin, you've got those 10 lines of code repeated hundreds of times.

Mixins are good with parameters, but avoid them if you can.

Another solution is to use a regular class, but **extending** it. A preprocessor handles extends by defining the extending class immediately after every definition of the extended class. In CSS, comma-separated selectors all share the rules in the block. So you're not repeating the CSS properties, but now you're repeating CSS selectors. This isn't much of a step up from mixins. And not to mention, now that you're using a normal class, it will be available to the HTML.

A better solution is somewhat of a hack: still use a class, but &ldquo;hide&rsquo; it from the HTML by nesting it into a nonsensical ID selector. For example, in your CSS (or Less), define `#_  .boldred {&hellip;}` and extend it with the classes you need such as `.warning`. Yes, the class `.boldred` is still available to the HTML, but the styles will only apply if it's in an Element with `id="_"`, which I hope you'd never use, albeit valid. By the way, this is the one time you can use an ID selector in CSS (and it's really not even an ID selector; it's a hack). Other than this, *never* use ID selectors!






CSS Objects should be *named* semantically, for the *theoretical redesign future*, but should not *convey* semantics, i.e., provide any semantic meaning.

To "extend" an Element semantically, use HTML like `data-*`, or microdata (`itemscope` and `itemprop`), or ARIA roles.

CSS Interfaces, on the other hand, are permitted to be named "unsemantically", i.e., their names may describe their definitions. This is because Interface names are visible in CSS, so Objects can implement them, but they're not visible in HTML, so Elements cannot. Elements can only instantiate CSS Classes ("Objects").
