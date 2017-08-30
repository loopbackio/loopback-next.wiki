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

Pages that need some additional review.  These have some content/questions from the old [doc outline](Documentation-outline-(old)):

- [[Getting-started#outline]] - Do we want to follow any of this or can we just delete it?

  _(bajtos) I think the following items are not covered yet: How to install the command line utility; Using the utility to scaffold the skeleton app; Running the app (node ., npm start). The rest should be already covered by [[Thinking in LoopBack]]_

- [[Sequence#review-questions]]

  _(bajtos) "How to create a basic Sequence" is already described in the code snippet above the questions - the code shows the default sequence which does exactly the steps described in the questions._

- Missing a page for decorators(?): [[Documentation-outline-(old)#decorators]] or should this be covered in [[Writing Components]]?

  _(bajtos) IMO we need to types of content for decorators: one targeting people using existing decorators to build their apps, another targeting people writing components. [[Writing components]] should be covering the second group, we need a new page to cover the first (and larger!) group. Story created: https://github.com/strongloop/loopback-next/issues/552_

- [[Controllers#review-questions]]

  _(bajtos) I believe our content is covering all items from the outline, with the exception of error handling. Created https://github.com/strongloop/loopback-next/issues/551_

- [[Routes#review-questions]]

  _(bajtos) "Define schemas/definitions (aka Models) via API Specification (@api) controller" may be mising, but I think this should be covered by Controllers and it should be ok leave it out for now._

- [[Testing-Your-Application#review-questions]]

  _(bajtos) Uh oh, I need to review this page and update it to match the new content described in Thinking in LoopBack. Story created: https://github.com/strongloop/loopback-next/issues/553_

This content is missing altogether.  Is it still relevant?

- [[Documentation-outline-(old)#routes]]

  _(bajtos) I believe this is sufficiently covered by https://github.com/strongloop/loopback-next/wiki/Routes_

- [[Documentation-outline-(old)#schemas]]

  _(bajtos) created a task: https://github.com/strongloop/loopback-next/issues/554_

- [[Documentation-outline-(old)#model]]

  _(bajtos) I think this is partially covered by Repository page and the rest is P2 for the initial beta release, but I created a GH issue anyways: https://github.com/strongloop/loopback-next/issues/555_

The following are "stub pages" with little or no content and they are not in the navigation sidebar.  They should either be deleted, consolidated into other pages, or fleshed out & added to the sidebar:

- [[API Specification]]

  _(bajtos)_  I am ok to delete.

- [[Application]]

  _(bajtos) I am ok to delete, I think we should point people to Application class API docs instead._

- [[Calling other APIs and Web Services]]

  _(bajtos) This is similar to "Services" page, I am not sure what are the differences and whether we should keep both pages around or merge them. Anyhow, services are out of scope of the initial beta release. There are two related GH issues/stories: https://github.com/strongloop/loopback-next/issues/522 and https://github.com/strongloop/loopback-next/issues/451_

- [[Connector]]

  _(bajtos) Can be removed, we want to de-emphasise juggler 3.x concepts and encourage people to use their own ORMs. We should refer to existing LoopBack 3.x connector documentation instead of this page._

- [[DataSource]]

  _(bajtos) Similar to [[Connector]]. Let's point users to "Repositories" related content (in LoopBack Next) and the existing LoopBack 3.x documentation for datasources._

- [[Model]]

  _(bajtos) See https://github.com/strongloop/loopback-next/issues/555_

- [[Server]]

  _(bajtos) I think this is similar to [[Application]], let's point people to API docs._

- [[Services]]

  _(bajtos) This is similar to [[Calling other APIs and Web Services]]._

- [[Tools]]

  _(bajtos) This is out of scope of Beta release. See [Tooling-GA](https://github.com/strongloop/loopback-next/issues?q=is%3Aissue+is%3Aopen+label%3ATooling-GA) label on GitHub._

- [[Images]] (this looks superfluous - confirm)

  _(bajtos) I am not sure what's the purpose of this, maybe a place where to put banner & logo that LoopBack users can use? I am ok to remove it._

- [[Sketchpad]] - This has a lot of info, need to review.  Anything that can be used in docs?

  _(bajtos) This contains notes from our online discussions, most information is outdated by now. I think we should simply remove this page._

Rand will fold this into other docs as appropriate:
- [[Introduction to LoopBack Next development]] (original draft of Tetsuo's blog)
