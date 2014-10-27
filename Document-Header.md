The generic term **document** or **aricle** refers to one of two Elements:

- `html > body > main.Article` (if there is 1 writing on the page)
- `html > body article.Article` (if the page is a syndicate of multiple writings)

The top-level `header` Element of the article should contain the article title and any introductory information about the article. This includes document metadata.

# Marking Up Document Metadata

## Terms

The `dl.Docmeta` Object is an association list that describes this information in a specific way. In this association list, the following **terms** may be used:

- `<dt>Author</dt>`
- `<dt>Description</dt>`
- `<dt>Keywords</dt>`
- `<dt>Version History</dt>`

The **Author** should be a duplicate of the `meta[name="author"]` Element's `[content]` attribute.

The **Description** should be a duplicate of the `meta[name="description"]` Element's `[content]` attribute. The term **Summary** may be used in the case of a special document, such as an academic article.

**Keywords** may be used to organize similar documents. They should be a duplicate of the `meta[name="keywords"]` Element's `[content]` attribute, if that Element is present. The term **Tags** may be more commonly used for blog posts; **Keywords** for scholarly articles.

**Version History** indicates any major or minor edits made to the *content* of the document, including when its [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made *complete* and/or *released*. There need not be an indication of when the document was *drafted*. Edits to HTML source do not count as "content".

## Descriptions

The **Version History** group has **descriptions** (`dd` Elements) that correspond to times the document has been changed. The descriptions must appear in chronological order. No version numbers are given, only `time` Elements.

There must be at most 1 description corresponding to a document's time of *completion*, if applicable: a `dd.complete`.

There must be at most 1 description corresponding to a document's time of *release*, if applicable: a `dd.release`.

There may be any number of descriptions corresponding to document updates: `dd.update`. Note that `dd.complete` and `dd.release` each imply an update; there is no need to include the `.update` class on these special cases.

The *unique, most recent update*, whether a `dd.complete`, `dd.release`, or, in general, a `dd.update`, must also have the class `.latest` to indicate the most recent change. This most recent change should be the last `dd` in the **Version Hisotory** group.

## `time` Elements

Each `dd` in the *Version History* group contains exactly 1 `time[datetime]` Element. The value of the `[datetime]` attribute must be in the format

    YYYY-MM-DD HH:MM

Each `time[datetime]` represents the respective time the document was changed (either completed, released, or updated). It must contain HTML of the form

    MMM D, YYYY <span class="hm">HH:MM</span>

Alternatively, the contents of the `span.hm` timestamp may be in a more human-readable format such as `2:45 PM`.

## Non-essential Elements

Since the document's status is marked `complete` or `released` only once, there is only one `dd.complete` and one `dd.released`. These updates are *essential* to readers and/or collaborators. However, the document may be updated many times before or after either of these events, thus there may be many `dd.update`s. Some of these updates are non-essential. Likewise, the time-of-day shown in some (if not most) updates are non-essential.

To reduce clutter, `dd.update` Elements or `span.hm` Elements that are considered "non-essential" shall be given the boolean attribute `[hidden]`. This will retain semantics while reducing displayed content on the page (assuming, of course, that `[hidden] {display: none;}` is part of any implemented stylesheet).

The algorithms below are prescribed to determine whether a `dd.update` or `span.hm` should be hidden.

### Algorithm for hiding `dd.update` Elements

    Does the `dd.update` have class `.latest`?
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

### Algorithm for hiding `span.hm` Elements

    Is the `span.hm` a descendant of a `dd.complete`, `dd.release`, or `dd.latest`?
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

        <dt>Tags</dt>
        <dd>HTML</dd>
        <dd>semantic</dd>
        <dd>lists</dd>

        <dt>Version History</dt> <!-- note that some of these will be hidden via JavaScript algorithm -->
        <dd class="complete"><time datetime="2013-07-16 15:18">Jul 16, 2013 <span class="hm">3:18 PM</span></time></dd>
        <dd class="update"><time datetime="2013-08-01">Aug 1, 2013</time></dd>
        <dd class="update"><time datetime="2013-09-01">Sep 1, 2013</time></dd>
        <dd class="update"><time datetime="2013-12-10 12:00">Dec 10, 2013 <span class="hm">12 Noon</span></time></dd>
        <dd class="update"><time datetime="2014-01-20 12:00">Jan 20, 2013 <span class="hm">12 Noon</span></time></dd>
        <dd class="release"><time datetime="2014-02-02 12:00">Feb 2, 2014 <span class="hm">12 Noon</span></time></dd>
        <dd class="update"><time datetime="2014-03-01 12:00">Mar 1, 2014 <span class="hm">12 Noon</span></time></dd>
        <dd class="update"><time datetime="2014-03-05 12:00">Mar 5, 2014 <span class="hm">12 Noon</span></time></dd>
        <dd class="update"><time datetime="2014-03-07 11:45">Mar 7, 2013 <span class="hm">11:45 AM</span></time></dd>
        <dd class="update"><time datetime="2014-03-08 01:47">Mar 8, 2013 <span class="hm">1:47 AM</span></time></dd>
        <dd class="update latest"><time datetime="2014-03-08 14:53">Mar 8, 2013 <span class="hm">2:53 PM</span></time></dd>
    </dl>
