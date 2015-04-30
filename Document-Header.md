On an HTML page, it is common for there to be one or more written works. This document discusses how to mark up document metadata, or information about the document, for each type of written work.

**IMPORTANT NOTE: for the sake of conciseness, this document uses the notation `div?name` as a shorthand for `div[itemprop="name"]` in the microdata syntax.**

# Documents

The term **document** refers to the single written work present in an HTML file. The file features this document, as opposed to being a syndicate of many documents. The document should be marked up with the following:

    html > body > main.c-Document[itemscope][itemtype="https://schema.org/Article"]

Here, the document is present in the (unique) `body > main` element, because it is the single feature on the page. (Other non-featured, non-page-specific Elements should be present in `body` outside of `main`.) We use the `.c-Document` Component for styling purposes, and the [Schema.org itemtype Article](https://schema.org/Article) for microdata.

## `html > head`

In the case that the sole feature of the HTML page is one document, the document metadata, i.e., data about the document itself, should be contained in the `html > head` Element. In addition, other information such as character encoding, linked stylesheets, scripts, etc., may be present.

```html
<head>
  <title>‹title of document›</title>
  <meta name="author"      content="‹author(s) of the document›"/>
  <meta name="description" content="‹short summary of the document (not an abstract)›"/>
  <meta name="keywords"    content="‹comma-separated keywords or tags for the document›"/>
</head>
```

1. The `title` should contain the most accurate version of the document's title.
- The `[content]` of `meta[name="author"]` should be should be a list of author(s) of the document.
- The `[content]` of `meta[name="description"]` should be a short description or summary of the document. This should not be the document's abstract, if it has one. It should be a short preview of the document's content, which could show up in a search results page, for example.
- The `[content]` of `meta[name="keywords"]` should be a list of comma-separated tokens representing tags (for a blog post) or keywords (for an academic article) that can be used to organize similar documents.

## `.c-Document > header` Object

Because the HTML document features only one written work, it is acceptable, and even semantically correct, to mark up the document metadata using `meta` Element children of the `head` Element. However, since this information is not a descendant of the `main.c-Document[itemscope]` Element, it must present in the `main.c-Document[itemscope] > header`, and marked up with microdata. *But why do we need both?*

The difference between `html > head` and `.c-Document > header` is that the data in the former is used mainly for machines such as search engines and user agents, while the latter contains information presented to the user. Currently, there is no way to sync this information (*well, there is, but I'll get to that later*), so we must duplicate it. This section discusses the precise way in which this should be done.

```html
<main class="c-Document" itemscope itemtype="https://schema.org/Article">
  <header>
    <h1 itemprop="name headline">‹Document Title›</h1>
    ...
    <dl class="c-Document__Meta">
      <dt>Author</dt>
      <dd itemprop="author">‹duplicate of `[content]` of `head > meta[name="author"]`›</dd>
      <dt>Description</dt>
      <dd itemprop="description">‹duplicate of `[content]` of `head > meta[name="description"]`›</dd>
      <dt>Keywords</dt>
      <dd itemprop="keywords">‹token 1 in `[content]` of `head > meta[name="keywords"]`›</dd>
      <dd itemprop="keywords">‹token 2 in `[content]` of `head > meta[name="keywords"]`›</dd>
      <dd itemprop="keywords">‹token 3 in `[content]` of `head > meta[name="keywords"]`›</dd>
      <dt>Version History</dt>
      ...
    </dl>
  </header>
  ...
</main>
```

1. This is the most flexible rule. The `h1?name?headline`, that is, `h1[itemprop="name headline"]`, should contain the top-level title of the document. This may or may not duplicate the `head > title` Element, especially if the latter is very long. [html5doctor suggests methods of marking up document titles and subtitles.](http://html5doctor.com/howto-subheadings/) The reason we use both `"name"` and `"headline"` for `[itemprop]` values is that this Element serves as both: the name of the Article *is* its headline.
- The `dd?author` should be a duplicate of the author in the `head`.
- The `dd?description` should be a duplicate of the description in the `head`. Alternatively, authors may use the term *Summary* instead of *Description* in the corresponding `dt` (but the `[itemprop]` should still be `"description"`).
- Each `dd?keywords` should be one token in the list of keywords in the `head`. Alternatively, authors may use the term *Tags* instead of *Keywords* in the corresponding `dt` (but the `[itemprop]`s should still be `"keywords"`).
- [Version History](#version-history) is discussed below.

# Articles

In an HTML file that contains a syndicate of multiple written works, we use the term **article** to refer to one of those works. The most common example would be a blog page that syndicates all articles on the blog related to a certain keyword. An **article** should be marked up with the following:

    html > body >> article.c-Document[itemscope][itemtype="https://schema.org/Article"]

*Here we use the [CSS4 Editor's Draft descendant selector](http://dev.w3.org/csswg/selectors-4/#descendant-combinators) `>>` (that is, `a >> b {}` is equivalent to `a b {}`) to show that an `article` need not be a direct child of `body`: it may be contained in a `section`, for example.*

Now, since the HTML document features many works, the entire document metadata, that is, data describing the entire HTML file, is not specific to any one article. Thus we cannot mark up specific article metadata in the `html > head`. We can, however, still use the `dl.c-Document__Meta` Element described above. This Element should be nested inside the `article.c-Document[itemscope] > header`, along with the title and other microdata. The rules for these remain the same as before.


# Version History

Let's talk about version history. This refers to any major or minor edits made to the *content* of a document or article, including when its [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made *complete* and/or *released*. There need not be an indication of when the document was *drafted*. Edits to HTML source or CSS styling do not count as "content".

We will now clarify some vocabulary terms to minimize ambiguity. The term **edit** refers to [an actual change to a document or Element therein](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status#edits), where **update** refers to the metadata markup displayed to the reader indicating the time of edit. An update has a **timestamp**, the date and time of the edit, and a **time-of-day (TOD) marker**, a string indicating the time of day the update was made.

## Descriptions

The *Version History* group began with the last `dt` shown in the code block above. Each of its **descriptions** (`dd` Elements) is an update and it corresponds to its aforementioned edits. Each must be a  `dd.update`. This distinguishes the `dd` Elements after `<dt>Version History</dt>` from other `dd` Elements present in `dl.c-Document__Meta`. This section specifies how the descriptions should appear. The next section discusses the content of these descriptions.

- There may be any number of `dd.update`s, and they must appear in increasing chronological order. Currently, no version numbers are given, only timestamps. *[2015-04-30] Check back later; I might include a specification for how to include version numbers.*

- If applicable, there must be at most 1 description corresponding to a document's time of *completion*. It must be a `dd.update?dateCreated`.

- If applicable, there must be at most 1 description corresponding to a document's time of *release*. It must be a `dd.update?datePublished`.

- The *unique, most recent update*, whether a `dd.update?dateCreated`, `dd.update?datePublished`, or, in general, a `dd.update`, must also have `[itemprop="dateModified"]` to indicate the most recent change. This should be the last `dd` in the *Version Hisotory* group since they are ordered chronologically, but note that this might not be the `dd:last-child`, because there may be subsequent term-description groups in the association list.

## Timestamps

This section discusses the contents of each `dd.update` in the *Version History* group.

- Each `dd.update` contains exactly 1 `time[datetime]` Element (and possibly other Elements). The [value of the `[datetime]` attribute](http://www.w3.org/TR/html5/text-level-semantics.html#attr-time-datetime) must be in a format specified by HTML5, typically `YYYY-MM-DD HH:MM`.

- Optionally, the `dd.update` may contain a label indicating whether the update is **Complete** or **Released** (`?dateCreated` or `?datePublished`, respectively), or whether the update is the **Latest** (`?dateModified`). These labels may be `span.c-Label` Components.

- Each `time[datetime]` represents the respective time the document was updated. It must contain a human-readable datetime corresponding with the `[datetime]` attribute, and the time of day must be contained in a `span.tod`. Typical formats:
 - `Feb 29, 2012 <span class="tod">2:29 PM</span>` (absolute time)
  - `2 days ago <span class="tod">Noon</span>` (relative time)
  - `Easter, 2014 <span class="tod">after breakfast</span>` (fuzzy time)

## Example

```html
<dl class="c-Document__Meta">
  <dt>Author</dt>
  ...
  <dt>Description</dt>
  ...
  <dt>Keywords</dt>
  ...
  <dt>Version History</dt>
  <!-- note that some of these will be hidden via the JavaScript algorithms prescribed below -->
  <dd class="update" itemprop="dateCreated">
    <time datetime="2013-07-16 15:18">Jul 16, 2013 <span class="tod">3:18 PM</span></time>
    <span>Completed</span>
  </dd>
  <dd class="update"><time datetime="2013-08-01">Aug 1, 2013</time></dd>
  <dd class="update"><time datetime="2013-09-01">Sep 1, 2013</time></dd>
  <dd class="update"><time datetime="2013-12-10 12:00">Dec 10, 2013 <span class="tod">12 Noon</span></time></dd>
  <dd class="update"><time datetime="2014-01-20 12:00">Jan 20, 2013 <span class="tod">12 Noon</span></time></dd>
  <dd class="update" itemprop="datePublished">
    <time datetime="2014-02-02 12:00">Feb 2, 2014 <span class="tod">12 Noon</span></time>
    <span>Released</span>
  </dd>
  <dd class="update"><time datetime="2014-03-01 12:00">Mar 1, 2014 <span class="tod">12 Noon</span></time></dd>
  <dd class="update"><time datetime="2014-03-05 12:00">Mar 5, 2014 <span class="tod">12 Noon</span></time></dd>
  <dd class="update"><time datetime="2014-03-07 11:45">Mar 7, 2013 <span class="tod">11:45 AM</span></time></dd>
  <dd class="update"><time datetime="2014-03-08 13:47">Mar 8, 2013 <span class="tod">1:47 PM</span></time></dd>
  <dd class="update" itemprop="dateModified">
    <time datetime="2014-03-08 14:53">Mar 8, 2013 <span class="tod">2:53 PM</span></time>
    <span>Latest</span>
  </dd>
</dl>
```

## Non-essential Updates

Since the document's status is marked *complete* or *released* only once, there is only one `dd?dateCreated` and one `dd?datePublished` (at the most). Likewise, there is exactly one `dd?dateModified`. These updates are **essential** to readers and/or collaborators. However, the document may be updated many times before or after either of these events, thus there may be many `dd.update`s. Some of these updates are non-essential, especially if there are multiple updates in a day, for example. Likewise, the TOD marker shown in some (if not most) updates are non-essential.

To reduce clutter, `dd.update` Elements or `span.tod` Elements that are considered **non-essential** shall be given the boolean attribute `[hidden]`. This will retain semantics while reducing displayed content on the page (assuming, of course, that `[hidden] {display: none;}` is part of any implemented stylesheet).

The algorithms below are prescribed to determine whether a `dd.update` or `span.tod` should be hidden.

### Algorithm for hiding `dd.update` Elements

    Does the `dd.update` have an `[itemprop]` of `"dateCreated"`, `"datePublished"`, or `"dateModified"`?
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

**<abbr title="too long, didn't read">tl;dr</abbr>:** Essentially, the only updates shown are the following:
- completion, released, and latest updates
- any updates within the past 24 hours
- the first update of any day within the past week
- the first update of any month within the past 6 months
- the first update of any calendar year

### Algorithm for hiding `span.tod` Elements

    Is the `span.tod` a descendant of a `dd?dateCreated`, `dd?datePublished`, or `dd?dateModified`?
    Yes: DO NOTHING
    No:  Is the timestamp within the past 24 hours?
        Yes: DO NOTHING
        No:  ADD ATTRIBUTE `[hidden]`

### Notes

Whether or not a `dd.update` is hidden is determined by its corresponding timestamp, thus the program carrying out this algorithm would simply have to read the contents of the child `time[datetime]`. As well, whether or not a `span.tod` is hidden is determined precisely by its parent `time[datetime]`, but this is considerably more difficult to carry out.

The hiding of TOD markers is independent of the hiding of the containing updates. Specifically,

- every `dd.update[hidden]` contains a `span.tod[hidden]`, but
- not every `span.tod[hidden]` is contained within a `dd.update[hidden]`.

The reason for this is twofold: (1) the algorithms are prescribed in such a way that the criteria met by hiding a `dd.update` automatically meet the criteria for hiding a `span.tod`, but more rudimentarily, (2) the `[hidden]` attribute is inherited per the [HTML Specification](http://www.w3.org/TR/html5/editing.html#the-hidden-attribute).
