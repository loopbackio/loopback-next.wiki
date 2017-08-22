- [Overview](#overview)
- [API Documentation](#api-documentation)
- [Loose Ends](#loose-ends)

## Overview

LoopBack.next is currently in alpha release and in process of being documented. 

Until beta release, **the docs will be the "source of truth" or specification for LoopBack.next**. If examples in the documentation fail to run it is likely that something is not yet implemented. These items should be marked with **missing** or **not implemented**.

We are documenting the project this way because we need a concrete specification for how all the moving parts work together from an end user perspective. 

**EXCEPTION:** API documentation, generated from code comments, should always reflect the actual implemented code, regardless of whether it matches the other documentation or the planned final implementation.

After beta release, this approach will change to a more standard one in which code is the source of truth, and documentation reflects the code.

## Schedule

Below is in reverse chronological order:

- 9/30 Beta release
- Final tech review of docs for beta
- Move docs from wiki to loopback.io
- Final revisions of wiki content
- Promote master branch of apidocs.strongloop.com, to publish API docs for beta

## API Documentation

We will use [TypeDoc](http://typedoc.org/) for API documentation.

For beta release, we will publish API docs on http://apidocs.strongloop.com.

**Temporary API Reference (pre-beta)**

*   [authentication](https://strongloop.github.io/loopback-next-apidocs/pac-auth/index.html)
*   [context](https://strongloop.github.io/loopback-next-apidocs/pac-context/index.html)
*   [core](https://strongloop.github.io/loopback-next-apidocs/pac-core/index.html)
*   [openapi-spec](https://strongloop.github.io/loopback-next-apidocs/pac-open-api-spec/index.html)
*   [openapi-spec-builder](https://strongloop.github.io/loopback-next-apidocs/pac-open-api-spec-builder/index.html)
*   [repository](https://strongloop.github.io/loopback-next-apidocs/pac-repository/index.html)

## Loose Ends

- [[Persisting Data with Repositories]] - Can this be consolidated with [[Repositories]]?

Pages that need some additional review.  These have some content/questions from the old [doc outline](Documentation-outline-(old)):

- [[Getting-started#outline]] - Do we want to follow any of this or can we just delete it?
- [[Sequence#review-questions]]
- Missing a page for decorators(?): [[Documentation-outline-(old)#decorators]] or should this be covered in [[Writing Components]]?
- [[Controllers#review-questions]]
- [[Routes#review-questions]]
- [[Testing-Your-Application#review-questions]]

This content is missing altogether.  Is it still relevant?
- [[Documentation-outline-(old)#routes]]
- [[Documentation-outline-(old)#schemas]]
- [[Documentation-outline-(old)#model]]

The following pages exist in the wiki, but are not in the navigation sidebar.  They should either be consolidated with other pages, added to the sidebar, deleted, or included in the docs in some other way.  Most importantly, they should not be forgotten!

These are "stub pages with little or no content - need to either delete or complete:
- [[API Specification]]
- [[Application]]
- [[Calling other APIs and Web Services]]
- [[Connector]]
- [[DataSource]]
- [[Model]]
- [[Server]]
- [[Services]]
- [[Tools]]
- [[Images]] (this looks superfluous - confirm)
- [[Sketchpad]] - This has a lot of info, need to review.  Anything that can be used in docs?

Rand will fold this into other docs as appropriate:
- [[Introduction to LoopBack Next development]] (original draft of Tetsuo's blog)
