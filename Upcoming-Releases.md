_Previously, we divided our development effort into 3 streams: Core (Foundation of LoopBack framework), Tooling (Command line support for artifact generation), Juggler (Data persistence to databases).  We then come to realize that these 3 streams cannot be completely separated in order to provide a more cohesive developer experience to our users. It creates the classical waterfall problem where fundamental design issues are discovered towards the end of the project, when components built in isolation are finally put together, and when it's too late and expensive to change the design significantly. Instead, we decided to split our work into incremental vertical slices that cover all aspects for developer experience, end-to-end. The upcoming releases have been modified in 2017Q4 to reflect this change._

## 🔮 LoopBack4 MVP/Walking Skeleton 🔮

 - Second official Developer Preview release for __LoopBack v4__
 - Not suitable for production
 - Subsequent releases may have minor breaking changes
 - Target: June 2018 (subject to change)

In order to make our planning and feature prioritization easier, we have identified a very small application that covers the most important aspects of application development (see https://github.com/strongloop/loopback4-example-getting-started). For our next milestone, we would like to enable application developers to built similar applications while keeping the source code clean and well organized, while providing necessary tooling to make the development experience pleasant.

We are using the concepts of a [Minimal Viable Product](https://en.wikipedia.org/wiki/Minimum_viable_product) and a [Walking Skeleton](http://alistair.cockburn.us/Walking+skeleton) to help us decide what is required and more importantly, what does not belong to this upcoming release. See [GitHub issue #696](https://github.com/strongloop/loopback-next/issues/696)for more details.

*__User experience:__*

- Able to use the tooling to scaffold a LB4 application
- A conventional project layout supported by runtime tooling (convention over configuration). For example, all controller files following the convention will be automatically loaded and registered with the application.
- Data-access layer allowing the application to interact with backend systems, supporting all existing LoopBack 3.x database connectors.

*__What we'll do:__*
- Tooling to scaffold an app, add a model & repository, add a controller, etc.
- A conventional bootstrapper that can automatically discover, load and register supported artifacts

*__Target audience:__*

Application developers and everyone else.

*__What extension developers can do:__*

Continue to build extensions

*__What application developers can do:__*

Build new application using LB4

*__What is out of scope__*

The text below is a snapshot of [GitHub issue #696](https://github.com/strongloop/loopback-next/issues/696) from 2018-01-19, please check the issue for an up-to-date list.

 - ORM/juggler refactorings - we will keep using existing loopback-datasource-juggler
 - Documentation on advanced topics going beyond MVP scope - we will cover best practices/recommended paths only.
 - Authentication and authorization, ACL
 - Other transports/protocols (gRPC, etc.), we will support REST API only
 - Automagic REST API for model relations
 - Writing applications in pure ES2017
 - Migration from LB3
 - Top-down (api-spec-first) approach for building applications

## 🔮 LoopBack4 Beta 🔮

 - Beta release
 - Subsequent releases will have no breaking changes (only patches, bugfixes and additional features)
 - Target: 2H2018

*__User experience:__*
- Able to use the tooling to scaffold a LB4 application
- Able to declare artifacts in JSON/YAML files, such as model definitions and datasources
- Able to interact with backend system, e.g. internal REST APIs, database, legacy SOAP web services

*__What we'll do:__*
- Declarative metadata and bootstrapping
- More extension to achieve functional parity, e.g. authorization support
- Guide to migrate LB3 application to LB4

*__Target audience:__*
Application developer and everyone else

*__What extension developers can do:__*
Continue to build extensions

*__What application developers can do:__*
- Build new application using LB4
- Migrate LB3 app to LB4


## 🔮 LoopBack4 GA 🔮

 - First official release for __LoopBack v4__
 - Ready for production
 - Target: 1Q2019

---

# _Previous releases_

## 🕰️ Developer Preview #1 🕰️

 - First official Developer Preview release for __LoopBack v4__
 - Not suitable for production
 - Subsequent releases may have minor breaking changes
 - Status: Released on November 2017

*__Purpose:__*

- LB framework can be extended by having extensions. Community can help in contribution.  They can use the existing reference implementation, or swap out/extend it. 
- Command line support for scaffolding LoopBack4 applications and extensions
- Preview the API creation experience based on OpenAPI Spec and Controller implementation
- Preview the Repository based data persistence

*__What we've done (will do):__*
- Rebase and rewrite the core
- Validate the core design by implementing an REST/HTTP invocation chain

*__Target audience:__*
- Extension developers
- Preview for application developer

*__What extension developers can do:__*
- Tell us what you want for extensions (https://github.com/strongloop/loopback-next/issues/509)
- Start building extensions.  We'll help! 

## 🥇 v4.0.0-alpha-1 (Alpha) 🥇

 - First official release of the new LoopBack v4 core
 - Not suitable for production
 - Subsequent alpha releases will have major breaking changes
 - Status: Already released

