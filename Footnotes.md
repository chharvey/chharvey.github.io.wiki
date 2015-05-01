# Introduction

Footnotes are annotations that can be taken out of context. A common way to insert some out-of-context annotations would be in parenthetical remarks (such as this one, using [only punctuation and no HTML markup](file:///Users/Chris/Repositories/chharvey.github.io/blog/semantic-punctuation.html)), or using the `small` Element <small>such as this one</small>, or a combination of both.

Footnotes, on the other hand, are meant to interrupt the prose as minimal as possible, so they must be taken out of the prose and inserted into another section. Since footnotes are too short to be considered "content," they are not suitable in an `aside` Element. Rather, they belong in a section&rsquo;s `footer`.

A footnote is typically rendered as the following:

> Linking with Portals<sup>1</sup>

> <small><sup>1</sup> A play on words, or &ldquo;pun.&rdquo; The original slogan is [*Thinking with Portals*](http://www.thinkingwithportals.com/).</small>

## Vocabulary

The structure of a footnote system and vocabulary terms used in this document are as follows.

The document body copy is deemed **prose**. In prose, a **reference** is inserted where an annotation is to be made. In the example above, the reference occurs at "Linking with Portals." The reference then points to the **footnote**, an item in a **footnotes list** located in some footer (of a section or article). Above, the footnote would be the item that reads, "A play on words &hellip;" Indeed, the footnote itself may contain a "reference" or "work cited" (for example, in an academic article), but these terms are not used in this specification, so herebelow, **reference** refers to the location of the superscripted number in document prose.

# Writing with Footnotes

## Linking to a Footnote

Where a reference to a footnote occurs, the section text must contain a <code>sup &gt; a.Rf#rf-<var>‹foo›</var>[href="#fn-<var>‹foo›</var>"]</code>, where <code>#rf-<var>‹foo›</var></code> is the link to the to the corresponding footnote identified by <code>#fn-<var>‹foo›</var></code>. The text variable <var>‹foo›</var> should be some semantic identifier of the content in the reference prose. The content of <code>#rf-<var>‹foo›</var></code> must be a number (possibly automatically generated with server-side- or client-side-scripting), the index of the footnote.

For example, the index for the first footnote would be 1. The reference to that footnote would be in the prose text:

```html
Linking with Portals <sup><a class="Rf" id="rf-portals" href="#fn-portals">1</a></sup>
```

## Linking Back to the Reference

In the [footnotes list](#placement-of-footnotes-and-references) (discussed below), each footnote begins with at least one <code>sup &gt; a.Fn#fn-<var>‹foo›</var>[href="#rf-<var>‹foo›</var>"]</code>, where <code>#fn-<var>‹foo›</var></code> is the link back to the reference identified by <code>#rf-<var>‹foo›</var></code> in the document prose. The content of <code>#fn-<var>‹foo›</var></code> must be the same index as the content of <code>#rf-<var>‹foo›</var></code>.

As in the example above, the first footnote would begin with (at least):

```html
<sup><a class="Fn" id="fn-portals" href="#rf-portals">1</a></sup> A play on words …
```

Note that this footnote may begin with other links, if and only if there are other links in prose that also point to this footnote. The content of these footnote links, as well as the reference links in prose, should be numbers as well, with increasing indices.

*As of currently (2015-04-30), the author must be responsible for manually entering the numbers that appear in the reference anchor and the corresponding footnote anchor. CSS or JavaScript may be implemented soon to automate this task.*

## Multiple References and Footnotes

It is possible for a span of text in the document prose to have multiple footnote references, in the case that the span of text needs more than one note. Likewise, it is possible for a particular footnote to have multiple references in the document text, in the case that those parts of the document use the same footnote (for example, if the footnote cites a reference or work cited).

If more than one reference to the same footnote is required, for example, if the section contains multiple references to the same works cited, a *different* ordinal index is assigned to each link. This is contrary to Wikipedia's convention, where each reference to the footnote has the same index. *This may change in the future.*

> <q>You will be entirely on your own. Good luck.</q><sup>1</sup>

> <q>The Enrichment Center regrets to inform you that this next test is impossible.
Make no attempt to solve it.</q><sup>2</sup>

> <q>I&rsquo;m not angry.</q><sup>3</sup>

> <small><sup>1 2 3</sup> GLaDOS is known to have&mdash;enhanced the truth&mdash;on multiple occasions.</small>

The converse is true as well. If one reference contains multiple citations, requiring multiple footnotes, each link should have a different ordinal index.

> Multiple studies show that the effects of prolonged exposure to the Heavy Duty Super-Colliding Super Button are not part of this test.<sup>1 2 3</sup>

> <small><sup>1</sup> Test Chamber 1</small>

> <small><sup>2</sup> Test Chamber 2</small>

> <small><sup>3</sup> Test Chamber 3</small>

In either case, multiple `a.Rf` or `a.Fn` Objects, separated by spaces, should be in the same `sup` Element.

# Placement of Footnotes and References

A footnote list must be **scoped** within the closest ancestor sectioning content Element (a `section`, `article`, `aside`, `nav`, or `body`) that contains its corresponding references. If multiple sections contain references, separate footnote lists must be scoped within each of those sections. The indices of references and footnotes should *restart* at the beginning of each scope. In the case that authors want to consolidate all footnotes into one **endnote list**, this list can be scoped within the entire written work (whether that be an `article`, `main`, or `body` Element) and all other footnote lists can be removed.

A footnote (or endnote) list must be a `.c-ListFootnotes` Component, best instantiated as a `ul` Element. This list must contain at least zero `li` Elements, with each one containing one footnote as described above. The footnote(/endnote) list should be placed in a `footer` at the bottom of its **scope**, along with any other possible `footer` Elements.



[The following suggestion is made by the APA](https://owl.english.purdue.edu/owl/resource/560/04/):
Numbered superscripts should follow *after* almost any punctuation mark, including quotation marks. The exception is that the superscript should be placed *just inside* dashes and parentheses.

> This first test involves something the lab boys call &ldquo;repulsion gel.&rdquo;<sup>1</sup>

> We implanted a tiny microchip&mdash;about the size of a postcard<sup>2</sup>&mdash;into your skull.

> <small><sup>1</sup> this is not blue paint</small>

> <small><sup>2</sup> how small were postcards in 1958?</small>

# Code Example

```html
<section>
  <p>
    <q>You will be entirely on your own. Good luck.</q>
    <sup><a class="Rf" id="rf-goodluck" href="#fn-goodluck">1</a></sup>
  </p>
  <p>
    <q>I’m not angry.</q>
    <sup><a class="Rf" id="rf-angry" href="#fn-angry">2</a></sup>
  </p>
  <footer>
    <ul class="c-ListFootnotes">
      <li>
        <sup>
          <a class="Fn" id="fn-goodluck" href="rf-goodluck">1</a>
          <a class="Fn" id="fn-angry" href="rf-angry">2</a>
        </sup>
        GLaDOS is known to have—enhanced the truth—on multiple occasions.
      </li>
    </ul>
  </footer>
</section>
<section>
  <p>
    Multiple studies show that the effects of prolonged exposure to the Heavy Duty Super-Colliding Super Button are not part of this test.
    <sup>
      <a class="Rf" id="rf-study1" href="#fn-study1">1</a>
      <a class="Rf" id="rf-study2" href="#fn-study2">2</a>
    </sup>
  </p>
  <footer>
    <ul class="c-ListFootnotes">
      <li>
        <sup><a class="Fn" id="fn-study1" href="rf-study1">1</a></sup>
        Test Chamber 1
      </li>
      <li>
        <sup><a class="Fn" id="fn-study2" href="rf-study2">2</a></sup>
        Test Chamber 2
      </li>
    </ul>
  </footer>
</section>
```
