![](https://raw.githubusercontent.com/strongloop/loopback-next/master/docs/img/request%20routing.png?token=AAcNlE8Eaj2TeAjYAb3OOjVOelophNrRks5Ypy5zwA%3D%3D)


**Design Time**

The design time `APIDefinition` is a super-set of the OpenAPI specification. This allows you to define your APIs using vanilla swagger, and also use additional capabilities provided by LoopBack.

 - `Find` - the name of the `Controller` method to handle the implementation of this operation (endpoint).
 - `Notes` - the response description of the data returned by the operation and how it maps to the `return` of the `Controller` method. Eg. which status code it should respond with.

**Run Time**

Requests are routed using the API definition's `baseUrl` and the operation's `verb` and `path`. In the diagram above, the `baseUrl` is `/the/notes` and the operation verb and path are `GET /`.
 
