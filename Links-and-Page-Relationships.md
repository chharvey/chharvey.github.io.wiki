# Links and Page Relations

**Pages can be logically related to one another, in that the content on those pages is related. The logical relation between pages is independent of the physical locations of those pages in the file system.*

A *logical relative* to a page **A**, is another page **B** that is related in content to **A**. The logical relation between **A** and **B** has nothing to do with their locations in the file directory, but rather a &ldquo;semantic filetree&rdquo; that describes how the pages are related. For example, the *logical root* is the home page of the site. This file may or may not exist at the root of the filetree.

Page **B** can be related to page **A** in different ways:

- **B** may be a <dfn id="d-logical-child>logical child</dfn> of **A**, indicating that the content of **B** is a subset or tangential extension of the content of **A**.
- **B** may be a *logical sibling* of **A**, but only if **A** and **B** are both [children](d-logical-child) of the same page. This implication is unidirectional. That is, if A and B are children of the same parent C, they may not be logical siblings: they may be in separate groups of children of C. In that case, A and B can be thought of as “step-siblings.”
- B may be the unique logical parent of A, in other words, A is a child of B.