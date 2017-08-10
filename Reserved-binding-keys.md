WIP - see https://github.com/strongloop/loopback-next/issues/156

The following list documents the set of reserved binding keys and should not be modified by an application as they are used by @loopback. The list provides the type and description for each binding so you may use the result but under no circumstances should an application override them directly.

**Do not override these in your application**

**TODO:** Proposed list of binding keys to consider reserved for potential future use?  
- `loopback.core.*` or `loopback.*` or `lb-next.*` 
- `connectors.*`

## Package: authentication
|Name|Type|Description|
|---|---|---|
|`authentication.strategy`|`Provider<Strategy>`|Provider for a [passport](http://passportjs.org/) strategy|
|`authentication.actions.authenticate`|`Provider<AuthenticateFn>`|Provides the authenticate function to be called in Sequence action.|
|`authentication.operationMetadata`|`AuthenticationMetadata`|Authentication Metadata|

## Package: context
_None_

## Package: core
|Name|Type|Description|
|---|---|---|
|`sequence.actions.findRoute`|`FindRoute`|_**Default function / Sequence action**_ to find the route for a given request|
|`sequence.actions.parseParams`|`ParseParams`|_**Default function / Sequence action**_ to parse a request for arguments to be passed to the controller|
|`sequence.actions.invokeMethod`|`InvokeMethod`|_**Default function / Sequence action**_ to invoke the operation method defined for the requested route|
|`sequence.actions.send`|`Send`|_**Default function / Sequence action**_ to send the response back to client|
|`sequence.actions.reject`|`Reject`|_**Default function / Sequence action**_ to reject the request with an error|
|`sequence.actions.logError`|`LogError`|_**Default function / Sequence action**_ to log information about a failed request|
|`controller.current.ctor`|`ControllerClass`|The controller for the current request|
|`controller.current.operation`|`string`|Name of the operation for the current request|
|`controller.method.meta`|_**???**_|_**Metadata for a given controller**_|
|`http.request`|`ServerRequest`|The raw `http` request object|
|`http.request.context`|`Context`|Request level context|
|`http.response`|`ServerResponse`|The raw `http` response object|
|`controllers.${controller.name}`|_**?Controller?**_|The controller's bound to the application|
|`routes.${route.verb}.${route.path}`|`RouteEntry`|Route entry specified in api-spec|
|`api-spec`|`OpenApiSpec`|OpenAPI Specification describing your application's routes|
|`components.${component.name}`|`Component`|Components used by your application|
|`sequence`|`SequenceHandler`|Class that implements the sequence for your application|
|`http.port`|`number`|HTTP Port the application will run on|

## Package: example-codehub
_**Need to document? -- Not part of framework.**_

## Package: openapi-spec
_None_

## Package: openapi-spec-builder
_None_

## Package: repository
_None_

## Package: testlab
_None_