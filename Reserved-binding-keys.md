WIP - see https://github.com/strongloop/loopback-next/issues/156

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
|`sequence.actions.findRoute`|`FindRoute`|*_Default function / Sequence action_* to find the route for a given request|
|`sequence.actions.parseParams`|`ParseParams`|*_Default function / Sequence action_* to parse a request for arguments to be passed to the controller|
|`sequence.actions.invokeMethod`|`InvokeMethod`|*_Default function / Sequence action_* to invoke the operation method defined for the requested route|
|`sequence.actions.send`|`Send`|*_Default function / Sequence action_* to send the response back to client|
|`sequence.actions.reject`|`Reject`|*_Default function / Sequence action_* to reject the request with an error|
|`sequence.actions.logError`|`LogError`|*_Default function / Sequence action_* to log information about a failed request|
|`controller.current.ctor`|`ControllerClass`|The controller for the current request|
|`controller.current.operation`|`string`|Name of the operation for the current request|
|`controller.method.meta`|???|*_Metadata for a given controller_*|
|`http.request`|`ServerRequest`|The raw `http` request object|
|`http.request.context`|`Context`|Request level context|
|`http.response`|`ServerResponse`|The raw `http` response object|
|`controllers.${controller.name}`|?Controller?|The controller's bound to the application|
|`routes.${route.verb}.${route.path}`|`RouteEntry`|Route entry specified in api-spec|
|`api-spec`|`OpenApiSpec`|OpenAPI Specification describing your application's routes|
|`components.${component.name}`|`Component`|Components used by your application|
|`sequence`|`SequenceHandler`|Class that implements the sequence for your application|
|`http.port`|`number`|HTTP Port the application will run on|

## Package: example-codehub
_Need to document? -- Not part of framework._

## Package: openapi-spec
_None_

## Package: openapi-spec-builder
_None_

## Package: repository
|Name|Type|Description|
|---|---|---|
||||

## Package: testlab
|Name|Type|Description|
|---|---|---|
||||