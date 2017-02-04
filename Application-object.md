```
class Application extends Context {
 constructor(public pathToAppConfig : string) {
   server.listen()

   let app = this;
   this.bind('settings').toDynamicValue(function() {
     return await fs.readJSON(pathToAppConfig);
   });
   this.bind('loopback.controller.:name').toDynamicValue(function(name) {
     let pathsToControllers = app.get('pathsToControllers');
     let controllerDef = config.controllers[name];

     // load the module (eg. foo.controller.js)
     delete require.cache[path.resolve(controllerDef.path)];
     return require(controllerDef.path)[name];
   });

   this.bind('dataSources.:name').toDynamicValue((name) => {

   });
 }
}
```