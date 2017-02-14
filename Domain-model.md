# Architecture

![](https://raw.githubusercontent.com/strongloop/loopback-next/master/docs/img/domain.png?token=AAcNlHPiOHbo8zybUU4Q3XVZLdNe28Q4ks5YpfN5wA%3D%3D)

# Terminology 

## Controller (Resource) - Handling HTTP requests/responses
- MVC Controller (returns views)
- REST Controller (returns data)

What about other protocols such as gRPC or MQTT?

## Collection (Repository) - Handling DB access
- CRUD
- KV
- Custom

## Model - Representing schemas
- ValueObject (without ID)
- Entity (with ID)

What about DTO?

## Mixin - Representing interfaces?
- Properties
- Methods

## DataSource - A named configuration for a connector instance

## Connector - Implementing a set of operations to interact with its underlying backend

