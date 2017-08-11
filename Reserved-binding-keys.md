WIP - see https://github.com/strongloop/loopback-next/issues/156

The following list documents the set of binding keys reserved by various `@loopback` packages.The list provides the type and description for each binding so you may re-bind the keys to modify behaviour (just ensure the `Type` interface is maintained in your implementation). 

**TODO:** Proposed list of binding keys to consider reserved for potential future use?  
- `loopback.core.*` or `loopback.*` or `lb-next.*` 
- `connectors.*`

## Package: authentication
### Sequence Actions Bindings Keys
|Name|Type|Description|
|---|---|---|
|`authentication.actions.authenticate`|`AuthenticateFn`|Provides the authenticate function to be called in Sequence action.|

### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`authentication.strategy`|`Strategy`|Provider for a [passport](http://passportjs.org/) strategy|
|`authentication.operationMetadata`|`AuthenticationMetadata`|Authentication Metadata|

## Package: context
_None_

## Package: core
### Sequence Actions Binding Keys
|Name|Type|Description|
|---|---|---|
|`sequence.actions.findRoute`|`FindRoute`|Sequence action to find the route for a given request|
|`sequence.actions.parseParams`|`ParseParams`|Sequence action to parse a request for arguments to be passed to the controller|
|`sequence.actions.invokeMethod`|`InvokeMethod`|Sequence action to invoke the operation method defined for the requested route|
|`sequence.actions.send`|`Send`|Sequence action to send the response back to client|
|`sequence.actions.reject`|`Reject`|Sequence action to reject the request with an error|
|`sequence.actions.logError`|`LogError`|Sequence action to log information about a failed request|

### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`api-spec`|`OpenApiSpec`|OpenAPI Specification describing your application's routes|
|`bindElement`|`BindElement`|Convenience provider function to bind value to `Context`|
|`components.${component.name}`|`Component`|Components used by your application|
|`controllers.${controller.name}`|_**?Controller?**_|The controller's bound to the application|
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
_None_

## Package: openapi-spec-builder
_None_

## Package: repository
### Other Binding Keys
|Name|Type|Description|
|---|---|---|
|`repositories.

## Package: testlab
_None_