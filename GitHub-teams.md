Overview of LoopBack teams we have in [strongloop](https://github.com/strongloop) organization on GitHub.

# Status as of 2018-05-21

## "Us"
- [@strongloop/loopback-admins](https://github.com/orgs/strongloop/teamsloopback-admins)
- [@strongloop/lb-next-dev](https://github.com/orgs/strongloop/teamslb-next-dev)
- [@strongloop/loopback-devs](https://github.com/orgs/strongloop/teamsloopback-devs)
- [@strongloop/sq-lb-apex](https://github.com/orgs/strongloop/teamssq-lb-apex)
- [@strongloop/ibm-connectors](https://github.com/orgs/strongloop/teamsibm-connectors)
- [@strongloop/ibm-toronto](https://github.com/orgs/strongloop/teamsibm-toronto)
- [@strongloop/sq-lb-apex](https://github.com/orgs/strongloop/teamssq-lb-apex)

## Community members with commit bits

- [@strongloop/gulp-loopback-sdk-angular maintainers](https://github.com/orgs/strongloop/teamsgulp-loopback-sdk-angular-maintainers)
- [@strongloop/loopback maintainers](https://github.com/orgs/strongloop/teamsloopback-maintainers)
- [@strongloop/loopback-boot maintainers](https://github.com/orgs/strongloop/teamsloopback-boot-maintainers)
- [@strongloop/loopback-component-push maintainers](https://github.com/orgs/strongloop/teamsloopback-component-push-maintainers)
- [@strongloop/loopback-connector-mongodb maintainers](https://github.com/orgs/strongloop/teamsloopback-connector-mongodb-maintainers)
- [@strongloop/loopback-connector-postgresql maintainers](https://github.com/orgs/strongloop/teamsloopback-connector-postgresql-maintainers)
- [@strongloop/loopback-explorer maintainers](https://github.com/orgs/strongloop/teamsloopback-explorer-maintainers)
- [@strongloop/loopback-graphql maintainers](https://github.com/orgs/strongloop/teamsloopback-graphql-maintainers)
- [@strongloop/loopback-grpc maintainers](https://github.com/orgs/strongloop/teamsloopback-grpc-maintainers)
- [@strongloop/loopback-swagger maintainers](https://github.com/orgs/strongloop/teamsloopback-swagger-maintainers)
- [@strongloop/loopback4-mqtt maintainers](https://github.com/orgs/strongloop/teamsloopback4-mqtt-maintainers)

## Readonly loopback-next list

- [loopback.next](https://github.com/orgs/strongloop/teamsloopback-next)

# Proposed new structure

Teams not mentioned bellow will remain unchanged for now.

- `@strongloop/loopback-admins`: people with admin rights to LoopBack repos (pretty much same as now).
- `@strongloop/loopback-ibmers`: people paid by IBM with write access to all LoopBack 3.x, 4.x, juggler and connector repos.
- `@strongloop/loopback`: people with write access to all LoopBack4 repos. This team inherits from `@strongloop/loopback-ibmers`.
- `@strongloop/juggler`: people with write access to all juggler and connector repos. This team inherits from `@strongloop/loopback-ibmers`.

Why team inheritance? It allows us to have a single team containing everybody involved with LoopBack, both from the community and from IBM. With a single team, we can use features like
 - [team mentions](https://help.github.com/articles/basic-writing-and-formatting-syntax/#mentioning-people-and-teams)
 - [team discussions](https://help.github.com/articles/about-team-discussions/)

The following teams will be merged into `@strongloop/loopback` and removed:
- [@strongloop/loopback-graphql maintainers](https://github.com/orgs/strongloop/teamsloopback-graphql-maintainers)
- [@strongloop/loopback-grpc maintainers](https://github.com/orgs/strongloop/teamsloopback-grpc-maintainers)
- [@strongloop/loopback4-mqtt maintainers](https://github.com/orgs/strongloop/teamsloopback4-mqtt-maintainers)

The following teams will be deleted as they are no longer needed:
- [@strongloop/lb-next-dev](https://github.com/orgs/strongloop/teamslb-next-dev)
- [@strongloop/loopback-devs](https://github.com/orgs/strongloop/teamsloopback-devs)
