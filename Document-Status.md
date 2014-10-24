# Status

In technical documents and blog posts, the document and its descendants may be given the `[data-status]` attribute. This attribute specifies the *status* of the document or Element in question.

(On this page, the term "document" refers to the `main` Element if the work is self-contained (or the `body` Element if a `main` Element does not exist), or the `article` Element if it is part of a syndicate.)

The allowed values for the `[data-status]` attribute are defined below.

`data-status="draft"`
: The Element (or document) is still a work in progress. Any edits may be made at any time without warning or indication.

`data-status="complete"`
: The Element (or document) is mostly complete, but not yet ready for release. *Major edits* made to the Element must be indicated with `del[datetime]` and `ins[datetime]`. *Minor edits* may be made without indication.

`data-status="released"`
: The Element (or document) is ready for implementation. Once this is indicated, any *minor edits* made to that Element must be indicated with `del[datetime]` and `ins[datetime]`, and *major edits* must not be made. If a major edit is necessary, the author must *upgrade* the Element or document (see [upgrade](#edits) below).

## Inheritance

The **status** of an Element is recursively defined as: "The value of its `[data-status]` attribute, or if it does not have one, the **status** of its parent." If the value of `[data-status]` cannot be found while traversing up the DOM tree, then the **status** of that Element is considered `draft`.

In other words, the status is inherited, like some properties in CSS. If a child Element has a different value of `[data-status]` than its parent Element, the child's status overrides its parent's status. A status of `draft` is default if an ancestor `[data-status]` attribute cannot be found.

The rules on permissible children and descendants are outlined below.

- An Element whose status is `draft` *may* have a child with `[data-status="complete"]` or `[data-status="released"]`.
- An Element whose status is `complete` *may* have a child with `[data-status="released"]`.
- Though not advisable, an Element whose status is `complete` also *may* have a child with `[data-status="draft"]`. In this case, that child must not (yet) be considered as a part of its parent Element. That is, the parent must be treated as if the child did not exist (yet).
- An Element whose status is `released` *must not* have a child with `[data-status="complete"]` or `[data-status="draft"]`.
- If a parent Element has a different status than its child, and either Element changes its status such that both statuses match, then the child's `[data-status]` attribute is redundant and *should* be removed. This edit *should not* be indicated with `del` or `ins`.

## Edits

A **minor edit** is loosely defined as any edit to an Element or document that does not largely change its semantics. Examples include proofreads, editorial revisions (rearranging/organization of content), changing of tone/style/voice, and syntactical and grammatical edits.

A **major edit** is loosely defined as any edit to an Element or document that drastically changes its semantics. Examples include addition/deletion of child sections or other Elements, changing of the thesis or purpose of the document, or largely changing the content.

If an Element in a document (such as a section or paragraph) has a status of `released` but *major edits* must be made, an **element upgrade** is necessary. To upgrade an Element in a document, the author must delete the whole Element and insert a new version using `del[datetime]` and `ins[datetime]`. If this said Element were a child of a parent whose status is `draft` or `complete` (which should never be the case, since a document with status `released` should never contain an Element with status `draft` or `complete`), this would not be a problem as an edit such as this would be considered a *major edit*. However if this Element is a child of a parent whose status is `released`, then major edits are not permissible, so the parent itself must be *upgraded*. If that parent is the whole document, see below.

A **document upgrade** consists of simply an addition of a new document, along with some sort of indication *in both documents* that the new document supersedes the old one.

# Formalism

A formal document or specification and its content is deemed **normative** by default. This means that the content in the document is essential. If the content were changed or removed, the semantics of the document would be changed.

However, there may be some content in the document that is nonessential. If the content were changed ore removed, the semantics of the document would remain the same. Examples include extraneous/duplicate information, examples, notes, remarks, etc. This content is deemed **informative** and shall be given the `[data-informative]` boolean attribute. This attribute is inherited, such that all descendants of an Element with the `[data-informative]` attribute shall also be considered as **informative** content.
