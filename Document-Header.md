On an HTML page, it is common for there to be one or more written works. This document discusses how to mark up document metadata, or information about the document, for each type of written work.

# Documents

The term **document** refers to the single written work present in an HTML file. File features this document, as opposed to being a syndicate of many articles. The document should be marked up with the following:

    html > body > main.Article[itemscope][itemtype="http://schema.org/Article"]

Here, the document is present in the (unique) `body > main` element, because it is the single feature on the page. (Other non-featured, non-page-specific Elements should be present in `body` outside of `main`.) We use the class `.Article` for styling purposes, and the [Schema.org itemtype Article](http://schema.org/Article) for microdata. It is important to note that these mechanisms use the word &ldquo;Article&rdquo; even though we are referring to **documents**. **Articles**, which also use these mechanisms, are discussed in the next section.

In the case that the sole feature of the HTML page is one document, the document metadata, i.e., data about the document itself, should be contained in the `html > head` Element. In addition, other information such as character encoding, linked stylesheets, scripts, etc., may be present.

    <head>
      <title>‹title of document›</title>
      <meta name="author"      content="‹author(s) of the document›"/>
      <meta name="description" content="‹short summary of the document (not an abstract)›"/>
      <meta name="keywords"    content="‹comma-separated keywords or tags for the document›"/>
    </head>

1. The `title` should contain the most accurate version of the document&rsquo;s title.
- The `[content]` of `meta[name="author"]` should be should be a list of author(s) of the document.
- The `[content]` of `meta[name="description"]` should be a short description or summary of the document. This should not be the document&rsquo;s abstract, if it has one. It should be a short preview of the document&rsquo;s content, which could show up in a search results page, for example.
- The `[content]` of `meta[name="keywords"]` should be a list of comma-separated tokens representing tags (for a blog post) or keywords (for an academic article) that can be used to organize similar documents.

Because the HTML document features only one written work, it is acceptable, and even semantically correct, to mark up the document metadata using `meta` Element children of the `head` Element. However, since this information is not a descendant of the `main.Article[itemscope]` Element, it must present in the `main.Article[itemscope] > header`, and marked up with microdata. *But why do we need both?*

The difference between `html > head` and `main > header` is that the data in the former is used mainly for machines such as search engines and user agents, while the latter contains information presented to the user. Currently, there is no way to sync this information (*well, there is, but I&rsquo;ll get to that later*), so we must duplicate it. This section discusses the precise way in which this should be done.

    <main class="Article" itemscope="" itemprop="http://schema.org/Article">
      <header>
        <h1 itemprop="name headline">‹Document Title›</h1>
        ...
        <dl class="Docmeta">
          <dt>Author</dt>
          <dd itemprop="author">‹duplicate of `[content]` of `head > meta[name="author"]`›</dd>

          <dt>Description</dt>
          <dd itemprop="description">‹duplicate of `[content]` of `head > meta[name="description"]`›</dd>

          <dt>Keywords</dt>
          <dd itemprop="keywords">‹token 1 in `[content]` of `head > meta[name="keywords"]`›</dd>
          <dd itemprop="keywords">‹token 2 in `[content]` of `head > meta[name="keywords"]`›</dd>
          <dd itemprop="keywords">‹token 3 in `[content]` of `head > meta[name="keywords"]`›</dd>

          ...
        </dl>
      </header>
      ...
    </main>

1. This is the most flexible rule. The `h1[itemprop="name headline"]` should contain the top-level title of the document. This may or may not duplicate the `head > title` Element, especially if the latter is very long. [html5doctor suggests methods of marking up document titles and subtitles.](http://html5doctor.com/howto-subheadings/) The reason we use both `"name"` and `"headline"` for `[itemprop]` values is that this Element serves as both: the name of the Article *is* its headline.
- The `dd[itemprop="author"]` should be a duplicate of the author in the `head`.
- The `dd[itemprop="description"]` should be a duplicate of the description in the `head`. Alternatively, authors may use the term &ldquo;Summary&rdquo; instead of &ldquo;Description&rdquo; in the corresponding `dt` (but the `[itemprop]` should still be `"description"`).
- Each `dd[itemprop="keywords"]` should be one token in the list of keywords in the `head`. Alternatively, authors may use the term *Tags* instead of *Keywords* in the corresponding `dt` (but the `[itemprop]` should still be `"keywords"`).


# Articles

In an HTML file that contains a syndicate of multiple written works, we use the term **aricle** to refer to one of those works. The most common example would be a blog page that syndicates all articles on the blog related to a certain keyword. An **article** should be marked up with the following:

    html > body >> article.Article[itemscope][itemtype="http://schema.org/Article"]

*Here we use the [CSS4 Editor&rsquo;s Draft descendant selector](http://dev.w3.org/csswg/selectors-4/#descendant-combinators) `>>` (that is, `a >> b {}` is equivalent to `a b {}`) to show that an `article` need not be a direct child of `body`: it may be contained in a `section`, for example.*

Now, since the HTML document features many works, the entire document metadata, that is, data describing the entire HTML file, is not specific to any one article. Thus we cannot mark up specific article metadata in the `html > head`. We can, however, still use the `dl.Docmeta` Element described above. This Element should be nested inside the `article.Article[itemscope] > header`, along with the title and other microdata. The rules for these remain the same as before.


# Version History

Let&rsquo;s talk about version history. This refers to any major or minor edits made to the *content* of a document or article, including when its [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made *complete* and/or *released*. There need not be an indication of when the document was *drafted*. Edits to HTML source or CSS styling do not count as &ldquo;content&rdquo;.

# Draft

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
