# Status

In technical documents and blog posts, the `body` tag and its descendants may be given the `[data-status]` attribute. This attribute specifies the **status** of the document or Element in question.

The **status** of an Element is recursively defined as: "The value of its `[data-status]` attribute, or if it does not have one, the **status** of its parent." If the value of `[data-status]` cannot be found while traversing up the DOM tree, then the **status** of that Element is considered *undefined*.

In other words, the status is inherited, like some properties in CSS. If a child Element has a different value of `[data-status]` than its parent Element, the child's status overrides its parent's status.

The allowed values for the `[data-status]` attribute are defined below.

value | semantics
----- | ---------
`data-status="complete"` | The Element (or document) is ready for implementation. Once this is indicated, any edits made to that Element must be indicated with `del[datetime]` and `ins[datetime]`.
`data-status="draft"` | The Element (or document) is still a work in progress. Any edits may be made at any time without warning or indication.

## Notes

- An Element whose status is `complete` *must not* have any children with `[data-status="draft"]`.
- An Element whose status is `draft` *may* have a child with `[data-status="complete"]`. In this case, if the status of the parent changes from `draft` to `complete`, then the `[data-status="complete"]` attribute on the child is redundant and may be removed without any indication of edit (`del` or `ins`).

# Formalism

In addition to the `[data-status]` attribute, the `[data-*]` attribute specifies the level of "formalism" of content in a document. The value of the `[data-*]` attribute is independent of the value of the `[data-status]` attribute.

value | semantics
----- | ---------
`data-*="normative"` | The content is essential to the document or specification. If it were changed or removed, the semantics of the document/specification will be changed.
`data-*="informative"` | The content is nonessential to the document or specification (e.g., extraneous/duplicate information, examples, remarks). If it were changed or removed, the semantics of the document/specification will not be changed.
