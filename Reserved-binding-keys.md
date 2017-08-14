WIP - see https://github.com/strongloop/loopback-next/issues/156

Since [Dependency Injection](https://github.com/strongloop/loopback-next/wiki/Dependency-Injection) was introduced in LoopBack-Next, here some things to keep in mind when using it with regards to binding keys.

Different packages and components for LoopBack-Next may have some binding already defined. You can change the default behaviour by overriding the default binding, but you must ensure the interface of the new Binding is the same as the default (but behaviour can be different).

Following is a list that documents the binding keys in use by various `@loopback` packages and their `Type` so you can easily look at their interface in the [API Docs](). 

**Note for declaring new binding keys**

For component developers creating new Binding, to avoid conflict with other packages, it is recommended that the binding key start with the package name as the prefix. Example: `@loopback/authentication` component uses the prefix `authentication` for it's binding keys.

---

## Package: authentication
### Reserved Prefix
`authentication.*`

### Sequence Actions Bindings Keys
|Name|Type|Description|
|---|---|---|
|`authentication.actions.authenticate`|`AuthenticateFn`|Provides the authenticate function to be called in Sequence action.|

### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`authentication.currentUser`|`UserProfile`|Authenticated user profile for the current request|
|`authentication.operationMetadata`|`AuthenticationMetadata`|Authentication Metadata|
|`authentication.strategy`|`Strategy`|Provider for a [passport](http://passportjs.org/) strategy|

## Package: context
### Reserved Prefix
`context.*`

### Other Binding Keys
_None_

## Package: core
### Reserved Prefixes
`core.*`
`controllers.*`

### Sequence Actions Binding Keys
|Name|Type|Description|
|---|---|---|
|`sequence.actions.findRoute`|`FindRoute`|Sequence action to find the route for a given request|
|`sequence.actions.invokeMethod`|`InvokeMethod`|Sequence action to invoke the operation method defined for the requested route|
|`sequence.actions.logError`|`LogError`|Sequence action to log information about a failed request|
|`sequence.actions.parseParams`|`ParseParams`|Sequence action to parse a request for arguments to be passed to the controller|
|`sequence.actions.reject`|`Reject`|Sequence action to reject the request with an error|
|`sequence.actions.send`|`Send`|Sequence action to send the response back to client|

### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`application.apiSpec`|`OpenApiSpec`|OpenAPI Specification describing your application's routes|
|`bindElement`|`BindElement`|Convenience provider function to bind value to `Context`|
|`components.${component.name}`|`Component`|Components used by your application|
|`controllers.${controller.name}`|`ControllerClass`|The controller's bound to the application|
|`controller.current.ctor`|`ControllerClass`|The controller for the current request|
|`controller.current.operation`|`string`|Name of the operation for the current request|
|`controller.method.meta`|_**???**_|_**Metadata for a given controller**_|
|`getFromContext`|`GetFromContext`|Convenience provider function to return the `BoundValue` from the `Context`|
|`http.handler`|`HttpHandler`|The HTTP Request Handler|
|`http.port`|`number`|HTTP Port the application will run on|
|`http.request`|`ServerRequest`|The raw `http` request object|
|`http.request.context`|`Context`|Request level context|
|`http.response`|`ServerResponse`|The raw `http` response object|
|`routes.${route.verb}.${route.path}`|`RouteEntry`|Route entry specified in api-spec|
|`sequence`|`SequenceHandler`|Class that implements the sequence for your application|

## Package: example-codehub
_**Need to document? -- Not part of framework.**_

## Package: openapi-spec
### Reserved Prefix
`api-spec.*`

### Other Binding Keys
_None_

## Package: openapi-spec-builder
### Reserved Prefix
`spec-builder.*`

### Other Binding Keys
_None_

## Package: repository
### Reserved Prefixes
`repository.*`
`repositories.*`
`datasources.*`
`models.*`

### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`datasources.${dataSourceName}`|`DataSource`|Instance of a given datasource|
|`models.${modelName}`|`Model`|Instance of a given model|
|`repositories.${repositoryName}`|`Repository`|Instance of a given repository|

## Package: testlab
### Reserved Prefix
`testlab.*`

### Other Binding Keys
_None_