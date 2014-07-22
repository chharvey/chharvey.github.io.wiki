Footnotes are annotations that can be taken out of context. Since footnotes are too short to be considered &ldquo;content,&rdquo; they are not suitiable in an `aside` Element. Rather, they belong in the section&rsquo;s footer (represented by a `header` Element?).

# Writing with Footnotes

## Linking to a Footnote

Where a reference to a footnote occurs, the section text contains a <code>sup.Rf &gt; a.Link#rf<var>k</var>[href="#fn<var>k</var>"]</code>, where <code>#rf<var>k</var></code> is the link to the to the <var>k</var>th footnote identified by <code>#fn<var>k</var></code>. The content of <code>#rf<var>k</var></code> must be exactly <var>k</var>, the index of the footnote.

For example, the index <var>k</var> for the first footnote would be `1`. The reference to that footnote would be in the prose text:

    <sup class="Rf"><a class="Link" id="rf1" href="#fn1">1</a></sup>

## Linking Back to the Reference

In the [footnotes list](#placement-of-footnotes-and-references), each footnote begins with at least 1 <code>sup.Fn &gt; a.Link#fn<var>k</var>[href="#rf<var>k</var>"]</code>, where <code>#fn<var>k</var></code> is the link back to the reference identified by <code>#rf<var>k</var></code> in the document text. The content of <code>#fn<var>k</var></code> must be exactly <var>k</var>.

As in the example above, the first footnote would begin with (at least):

    <sup class="Fn"><a class="Link" id="fn1" href="#rf1">1</a></sup>

*As of currently (2014-07-22), the author must be responsible for manually entering the numbers that appear in the reference anchor and the corresponding footnote anchor. CSS or JavaScript will be implemented soon to automate this task.*

# Multiple References and Footnotes

It is possible for a span of text in the document prose to have multiple footnote references, in the case that the span of text needs more than one note. Likewise, it is possible for a particular footnote to have multiple references in the document text, in the case that those parts of the document use the same footnote (for example, if the footnote cites a reference or work cited).

If more than one reference to the same footnote is required, for example, if the section contains multiple references to the same works cited, a different ordinal index <var>k</var> is assigned to each link. Also, the number of links corresponds to the number of `sup.Rf` Objects (do not contain multiple links in the same `sup.Rf`). Furthermore, the footnote itself must be preceded by the same number of links equal to the number of references, containing the respective indices.

# Placement of Footnotes and References

A footnote list may be scoped within a particular `section`, `article`, or document (`body`). Whichever the case, the footnotes list must be in a `footer` Element at the bottom, along with any other possible `footer` Elements. A footnote list must be a <code>ul.List.Footnotes</code>. This list must contain at least 0 <code>li.Item</code> Objects, with each <code>.Item</code> containing one footnote as described above.

If a reference occurs at the end of a phrase, clause, or sentence in the section text, it must be displayed after the stopping punctuation mark. However, if it occurs at the end of a statement surrounded by parentheses, dashes, or any other delimiter, it must occur just inside the closing punctuation mark.
