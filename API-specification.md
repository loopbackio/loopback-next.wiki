An [OpenAPI](https://www.openapis.org) document containing metadata (verbs, paths, headers, etc) a client needs to make a valid request to the API.

<!--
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

For the api spec, it can be used for both bottom-up and top-down

# Top-down

For top-down, it has the complete info as swagger, for bottom-up, we can specify a subset, such as:

```basePath: '/'
paths:
  '/users/{username}':
    get:
      x-operation-name: getUserByName
```

The params/schemas should be inferred from LB.
We probably either need to add x-controller-name or expand x-operation-name to support `controller.method`
-->

---

Next: [[Controller]]