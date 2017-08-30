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

Below is a _rough_ schedule of events:

- 9/2 ?: Promote master branch of apidocs.strongloop.com, to publish API docs for beta
- 9/7-9/15: - Final revisions of wiki content
- 9/16: Move docs from wiki to loopback.io; Continue editing and improving docs loopback.io repo.
- 9/23 - 27: Final tech review for beta
- 9/31: Beta release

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

  _(bajtos): Yes please!_

### Pages that need additional review

These have some content/questions from the old [doc outline](Documentation-outline-(old)):

- [[Testing-Your-Application#review-questions]]

  _(bajtos) Uh oh, I need to review this page and update it to match the new content described in [[Thinking in LoopBack]]. Story created: https://github.com/strongloop/loopback-next/issues/553_

This content is missing altogether:

The following are "stub pages" with little or no content and they are not in the navigation sidebar.  They should either be deleted, consolidated into other pages, or fleshed out & added to the sidebar:

- [[Calling other APIs and Web Services]]

  _(bajtos) This is similar to "Services" page, I am not sure what are the differences and whether we should keep both pages around or merge them. Anyhow, services are out of scope of the initial beta release. There are two related GH issues/stories: https://github.com/strongloop/loopback-next/issues/522 and https://github.com/strongloop/loopback-next/issues/451_

- [[Model]]

  _(bajtos) See https://github.com/strongloop/loopback-next/issues/555_

Rand will fold this into other docs as appropriate:
- [[Introduction to LoopBack Next development]] (original draft of Tetsuo's blog)
