- [Overview](#overview)
- [API Documentation](#api-documentation)
- [Loose Ends](#loose-ends)

## Overview

LoopBack.next is currently in alpha release and in process of being documented. Read this brief guide to understand how to contribute to docs or how to consume the documentation.

Until beta release, **the docs will be the "source of truth" or specification for LoopBack.next**. If examples in the documentation fail to run it is likely that something is not yet implemented. These items should be marked with **missing** or **not implemented**.

We are documenting the project this way because we need a concrete specification for how all the moving parts work together from an end user perspective. Once we move to beta, this approach will certainly change to a more standard: code is the source of truth, documentation reflects the code.

**EXCEPTION:** API documentation, generated from code comments, should always reflect the actual implemented code, regardless of whether it matches the other documentation or the planned final implementation.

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

The following pages exist in the wiki, but are not in the navigation sidebar.  They should either be consolidated with other pages, added to the sidebar, deleted, or included in the docs in some other way.  Most importantly, they should not be forgotten!

- [[Persisting Data with Repositories]] - Can this be consolidated with [[Repositories]]?

These are "stub pages with little or no content - need to either delete or complete:
- [[API Specification]]
- [[Application]]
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
