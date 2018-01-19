_Previously, we divided our development effort into 3 streams: Core (Foundation of LoopBack framework), Tooling (Command line support for artifact generation), Juggler (Data persistence to databases.  We then come to realize that these 3 streams cannot be completely separated in order to provide a more cohesive developer experience to our users.  As a result, the upcoming releases have been modified to reflect this change._

## LoopBack4 Beta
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


## LoopBack4 GA
 - First official release for __LoopBack v4__
 - Ready for production
 - Target: 1Q2019

---

# Previous releases

## Developer Preview #1 - _NEW_

 - First official Developer Preview release for __LoopBack v4__
 - Not suitable for production
 - Subsequent beta releases will have minor breaking changes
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

## v4.0.0-alpha-1 (Alpha)

 - First official release of the new LoopBack v4 core
 - Not suitable for production
 - Subsequent alpha releases will have major breaking changes
 - Status: Already released

