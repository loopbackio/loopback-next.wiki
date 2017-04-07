## Domain Model diagram and explanation

(TODO)

## TypeScript vs JavaScript

(TODO)

Start here: [isssue #6](https://github.com/strongloop/loopback-next/issues/6) and most notably [this comment](https://github.com/strongloop/loopback-next/issues/6#issuecomment-272205289)

## What is an `Application`?

(TODO)

## What is a `Controller`?

In the Classic Loopback (2.x/3.x), models were mixing two responsibilities: how to access the data stored in 3rd party systems (databases, SOAP services, etc.) and how to provide a REST API to application's clients. This design made it easy to quickly builds a REST interface for an existing database, but made it difficult to customize the REST API and fine-tune it to the needs of application clients.

In LoopBack Next, we are moving to a well-known Model-(View-)Controller pattern, where the code responsible for data access and manipulation is separated from the code responsible for implementing the REST API.

So again, what's a `Controller`? 

A `Controller` is an ES6/TypeScript class that provides implementation of operations defined by application's REST API (see the next section). It implements application's business logic and acts as a bridge between the HTTP/REST API and Domain/Database models.

#### Example

```ts
export class UserController {
  public async getUserByName(username: string): Promise<UserResponse> {
    const user = await db.Users.findOne({where: {username}});
    if (!user) {
      throw createHttpError.NotFound(`User ${username} not found.`);
    }
    return new UserResponse(user);
  }
}
```

The code provides a `UserController` class that implements a single operation `getUserByName`.

## What is an `api` spec?

API specification describes the API provided by the application. In Classic Loopback, the API was controlled by models and their remote methods, and API specification in Swagger format was generated using `loopback-swagger` module.

In LoopBack Next, we want to support Top-down/API-first approach as a first-class citizen, to allow developers to focus on designing the best API for their clients first, and then work on an implementation that satisfies the API design. (Compare that to Classic Loopback, where you start with writing the code, and then the API design has to follow that implementation.)

### Example

```yaml
---
basePath: '/'
paths:
  '/users/{username}':
    get:
      x-operation-name: getUserByName
      responses:
        200:
          description: User details
          schema:
            $ref: '#/definitions/UserResponse'
        404:
          description: Error: the requested user was not found.
          schema:
            $ref: '#/definitions/ErrorNotFound'
```

The Swagger spec describes a single endpoint `GET /users/{username}` mapped to a controller method `getUserByName`.

## What is a `Repository`

(TODO)

## LoopBack 3 to 4

(TODO)

### What happened to models?

(TODO)

