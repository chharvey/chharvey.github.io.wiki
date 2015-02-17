Footnotes are annotations that can be taken out of context. A common way to insert some out-of-context annotations would be in parenthetical remarks (such as this one, using only punctuation and no HTML markup), or using the `small` Element <small>such as this one</small>, or a combination of both.

Footnotes, on the other hand, are meant to interrupt the prose as minimal as possible, so they must be taken out of the prose and inserted into another section. Since footnotes are too short to be considered &ldquo;content,&rdquo; they are not suitable in an `aside` Element. Rather, they belong in the section&rsquo;s footer (represented by a `footer` Element).

# Writing with Footnotes

## Linking to a Footnote

Where a reference to a footnote occurs, the section text must contain a <code>sup &gt; a.Rf#rf-<var>‹foo›</var>[href="#fn<var>‹foo›</var>"]</code>, where <code>#rf<var>‹foo›</var></code> is the link to the to the corresponding footnote identified by <code>#fn<var>‹foo›</var></code>. The text variable <var>‹foo›</var> should be some semantic identifier of the content in the reference prose. The content of <code>#rf<var>‹foo›</var></code> must be a number (possibly automatically generated with server-side- or client-side-scripting), the index of the footnote.

For example, the index for the first footnote would be 1. The reference to that footnote would be in the prose text:

    Linking with Portals <sup><a class="Rf" id="rf-portals" href="#fn-portals">1</a></sup>

## Linking Back to the Reference

In the [footnotes list](#placement-of-footnotes-and-references) (discussed below), each footnote begins with at least 1 <code>sup &gt; a.Fn#fn<var>‹foo›</var>[href="#rf<var>‹foo›</var>"]</code>, where <code>#fn<var>‹foo›</var></code> is the link back to the reference identified by <code>#rf<var>‹foo›</var></code> in the document prose. The content of <code>#fn<var>‹foo›</var></code> must be the same number as the content of <code>#rf<var>‹foo›</var></code>.

As in the example above, the first footnote would begin with (at least):

    <sup><a class="Fn" id="fn-portals" href="#rf-portals">1</a></sup> slatroP htiw gnikniL

Note that this footnote may begin with other links, if and only if there are other links in prose that also point to this footnote. The content of these footnote links, as well as the reference links in prose, should be numbers as well, with increasing indices.

*As of currently (2015-02-17), the author must be responsible for manually entering the numbers that appear in the reference anchor and the corresponding footnote anchor. CSS or JavaScript will be implemented soon to automate this task.*

## Multiple References and Footnotes

It is possible for a span of text in the document prose to have multiple footnote references, in the case that the span of text needs more than one note. Likewise, it is possible for a particular footnote to have multiple references in the document text, in the case that those parts of the document use the same footnote (for example, if the footnote cites a reference or work cited).

If more than one reference to the same footnote is required, for example, if the section contains multiple references to the same works cited, a different ordinal index <var>k</var> is assigned to each link. Also, **the number of links corresponds to the number of references** (do not contain multiple `a.Rf` Objects in the same `sup`). Furthermore, the footnote itself must be preceded by the same number of links equal to the number of references, containing the respective indices.

# Placement of Footnotes and References

A footnote list may be scoped within a particular `section`, `article`, or document (`body`). Whichever the case, the footnotes list must be in a `footer` Element at the bottom, along with any other possible `footer` Elements. A footnote list must be a <code>ul.Footnotes</code>. This list must contain at least 0 <code>li</code> Elements, with each one containing one footnote as described above.

If a reference occurs at the end of a phrase, clause, or sentence in the section text, it must be displayed after the stopping punctuation mark. However, if it occurs at the end of a statement surrounded by parentheses, dashes, or any other delimiter, it must occur just inside the closing punctuation mark.
