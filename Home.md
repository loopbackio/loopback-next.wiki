Welcome to the loopback-next wiki!

- Controller: Defines implementation of an API (remote methods in LB3)
  -  API definition (Swagger file)
- Repository: collection of data
  - Model: Schema of data in repo.
- Data source: Same as LB3 data source

### Dependency injection

How you can extend LoopBack.

Request context:
```
function getEnv( @inject('env') env:string) ) {
  console.log(env);
}
```

Application context

```
app.bind('name').to('foo');
```