The generic term **document** or **aricle** refers to one of two Elements:

- `html > body > main.Article` (if there is 1 writing on the page)
- `html > body article.Article` (if the page is a syndicate of multiple writings)

The top-level `header` Element of the article should contain the article title and any introductory information about the article. This includes document metadata.

# Marking Up Document Metadata

## Terms

The `dl.Docmeta` Object is an association list that describes this information in a specific way. In this association list, the following **terms** may be used:

- `<dt>Author</dt>`
- `<dt>Description</dt>` (or `<dt>Summary</dt>`)
- `<dt>Completed</dt>`
- `<dt>Released</dt>`
- `<dt>Updated</dt>`
- `<dt>Tags</dt>` (or `<dt>Keywords</dt>`)

The *Author* should be a duplicate of the `meta[name="author"]` Element's `[content]` attribute.

The *Description* should be a duplicate of the `meta[name="description"]` Element's `[content]` attribute. The term *Summary* may be used in the case of a special document, such as an academic article.

There need not be an indication of when the document was **drafted**.

*Completed* should indicate the time at which the document's [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made **complete**.

*Released* should indicate the time at which the document's [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made **released**.

*Updated* should indicate any time any edits, major and minor, were made to the *content* of the document, regardless of the document's status. Edits to HTML source do not count as "content".

*Tags* or *Keywords* may be used to organize similar documents. "Tags" are more common for blog posts; "Keywords" are more common for scholarly articles. In either case, these words should be present in the `<meta name="keywords" content="..."/>` tag.

## Descriptions

The *Completed*, *Released*, and *Updated* groups each have **descriptions** (`dd` Elements) that correspond to the appropriate time.

The *Completed* group must have exactly 1 description: a `dd.submit`. The *Released* group must have exactly 1 description: a `dd.release`. The *Updated* group may have many `dd.update` descriptions, but the *unique, most recent update* should be exactly 1 description represented by `dd.update.recent`.

Note: if the most recent submission is not an *Update* but rather when the article was *Completed* or *Released*, then the unique `dd.recent` may be in that respective group. (Thus it would be a `dd.complete.recent` or a `dd.release.recent`.)

## `time` Elements

Each `dd` in the *Completed*, *Released*, and *Updated* groups contains exactly 1 `time[datetime]` Element. The value of the `[datetime]` attribute must be in the format <var>YYYY</var>-<var>MM</var>-<var>DD</var> <var>HH</var>:<var>MM</var>.

Each `time[datetime]` represents the respective time the document was changed (either completed, released, or updated). It must contain HTML of the form

    MMM D, YYYY <span class="hm">HH:MM</span>

Alternatively, the contents of the `span.hm` timestamp may be in a more human-readable format such as `2:45 PM`.

## Non-essential Elements

Since the document's status is marked `complete` or `released` only once, there is only one `dd.complete` and one `dd.released`. These updates are essential to readers and/or collaborators. However, the document may be updated many times before or after either of these events, thus there may be many `dd.update`s. Some of these updates are non-essential. Likewise, the time-of-day shown in some (if not most) updates are non-essential.

To reduce clutter, `dd.update`s or `span.hm`s considered "non-essential" shall be given the boolean attribute `[hidden]`. This will retain semantics while reducing displayed content on the page (assuming, of course, that `[hidden] {display: none;}` is part of any implemented stylesheet).

The algorithms below are prescribed to determine whether a `dd.update` or `span.hm` should be hidden.

### Algorithm for hiding `dd.update`s

    Does the `dd.update` have class `.recent`?
    Yes: DO NOTHING
    No:  Is the update within the past 24 hours?
        Yes: DO NOTHING
        No:  Is the update within the past 7 days?
            Yes: Is this the first update of the day?
                Yes: DO NOTHING
                No:  ADD ATTRIBUTE `[hidden]`
            No:  Is the update within the past 6 months?
                Yes: Is this the first update of the month?
                    Yes: DO NOTHING
                    No:  ADD ATTRIBUTE `[hidden]`
                No:  Is the update the first update of *any* calendar year?
                    Yes: DO NOTHING
                    No:  ADD ATTRIBUTE `[hidden]`

Note that whether or not a `dd.update` is hidden is determined by its corresponding timestamp, thus the program carrying out this algorithm would have to read the contents of the `span.hm` inside. Whether or not a `span.hm` is hidden is determined precisely by its contents (see section below).

### Algorithm for hiding `span.hm`s

    Is the `span.hm` a descendant of a `dd.complete`, `dd.release`, or `dd.recent`?
    Yes: DO NOTHING
    No:  Is the timestamp within the past 24 hours?
        Yes: DO NOTHING
        No:  ADD ATTRIBUTE `[hidden]`

Note that the hiding of timestamps is independent of the hiding of the containing updates. Specifically, not all hidden `span.hm`s are contained in hidden `dd.update`s. (However, if a `dd.update` is hidden then its descendent `span.hm` is hidden.)

# Example

    <dl class="Docmeta">
        <dt>Author</dt>
            <dd>Chris Harvey</dd>
        <dt>Description</dt>
            <dd>A summary of ordered and unordered lists.</dd>
        <dt>Completed</dt>
            <dd class="complete"><time datetime="2013-07-16 15:18">Jul 16, 2013 <span class="hm">3:18 PM</span></time></dd>
        <dt>Updated</dt>
            <dd hidden=""><time datetime="2013-08-01">Aug 1, 2013</time></dd>
            <dd hidden=""><time datetime="2013-09-01">Sep 1, 2013</time></dd>
            <dd><time datetime="2013-12-10 12:00">Dec 10, 2013 <span class="hm">12 Noon</span></time></dd>
            <dd><time datetime="2014-01-20 12:00">Jan 20, 2013 <span class="hm">12 Noon</span></time></dd>
            <dd><time datetime="2014-02-02 12:00">Feb 2, 2014 <span class="hm">12 Noon</span></time></dd>
            <dd><time datetime="2014-03-01 12:00">Mar 1, 2014 <span class="hm">12 Noon</span></time></dd>
            <dd><time datetime="2014-03-05 12:00">Mar 5, 2014 <span class="hm">12 Noon</span></time></dd>
            <dd><time datetime="2014-03-07 11:45">Mar 7, 2013 <span class="hm">11:45 AM</span></time></dd>
            <dd><time datetime="2014-03-08 01:47">Mar 8, 2013 <span class="hm">1:47 AM</span></time></dd>
            <dd class="recent"><time datetime="2014-03-08 14:53">Mar 8, 2013 <span class="hm">2:53 PM</span></time></dd>
        <dt>Tags</dt>
            <dd>HTML</dd>
            <dd>semantic</dd>
            <dd>lists</dd>
    </dl>
