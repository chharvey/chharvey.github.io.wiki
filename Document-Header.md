The generic term **document** or **aricle** refers to one of two Elements:

- `html > body > main.Article` (if there is 1 writing on the page)
- `html > body article.Article` (if the page is a syndicate of multiple writings)

The top-level `header` Element of the article should contain the article title and any introductory information about the article. This includes document metadata.

# Marking Up Document Metadata

The `dl.Docmeta` Object is an association list that describes this information in a specific way. In this association list, the following **terms** (`dt` Elements) may be used:

- *Author*
- *Description* / *Summary*
- *Submitted*
- *Released*
- *Updated*
- *Tags* / *Keywords*

The *Author* should be a duplicate of the `meta[name="author"]` Element's `[content]` attribute.

The *Description* or *Summary* should be a duplicate of the `meta[name="description"]` Element's `[content]` attribute.

*Submitted* should indicate the time at which the document's [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made **complete**.

*Released* should indicate the time at which the document's [status](https://github.com/chharvey/chharvey.github.io/wiki/Document-Status) was made **released**.

*Updated* should indicate any time any edits, major and minor, were made to the *content* of the document. Edits to HTML source do not count as "content".

*Tags* / *Keywords* may be used to organize similar documents.

## `time` Elements

In the *Submitted*, *Released*, and *Updated* categories, each **description** (`dd` Element) contains exactly 1 `time[datetime]` Element. The value of the `[datetime]` attribute must be in the format <var>YYYY</var>-<var>MM</var>-<var>DD</var> <var>HH</var>:<var>MM</var>.

The *Submitted* category must have exactly 1 description: a `dd.submit > time[datetime]`. The *Released* category must have exactly 1 description: a `dd.release > time[datetime]`. In the *Updated* category, the *unique, most recent update* should be in the description represented by `dd.recent > time[datetime]`.

Each `time[datetime]` represents the time of update (or submission) and must contain HTML of the form `MMM D, YYYY <span class="hm">HH:MM</span>`. Alternatively, the contents of the timestamp (`span.hm`) may be in a more human-readable format such as `2:45 PM`. JS will (eventually) take care of automatically displaying or hiding the timestamp based on the time the page is loaded.

- `dd.submit > time[datetime] > .hm` and `dd.recent > time[datetime] > .hm` are always shown
- `time[datetime] > .hm` is only shown if `[datetime]` is within past 24 hours

The following flowchart describes when to "show" or "hide" updates. Updates are automatically shown. To "hide" an update, add the `[hidden]` boolean attribute to the `dd` corresponding to the update in question. This way, the update is still adds semantic value to the page.

	Is the update the submission date and/or most recent?
	Yes: always show (with timestamp)
	No: Is the update within the past 24 hours?
		Yes: show (with timestamp)
		No: Is the update within the past 7 days?
			Yes: Is this the first update of the day?
				Yes: show
				No: hide
			No: Is the update within the past 6 months?
				Yes: Is this the first update of the month?
					Yes: show
					No: hide
				No: Is the update the first update of a calendar year?
					Yes: show
					No: hide

## Example

	<dl class="Docmeta">
		<dt>Author</dt>
		  <dd>Chris Harvey</dd>
		<dt>Description</dt>
		  <dd>A summary of ordered and unordered lists.</dd>
		<dt>Submitted</dt>
		  <dd class="submit"><time datetime="2013-07-16 15:18">Jul 16, 2013 <span class="hm">3:18 PM</span></time></dd>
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
