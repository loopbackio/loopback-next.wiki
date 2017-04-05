Welcome to the loopback-next wiki!

- Controller: Defines implementation of an API
  -  API definition (Swagger file)
- Repository: collection of data
  - Model: Schema of data in repo.
- Data source: Same as LB3 data source

### Dependency injection

How you can extend LoopBack.

```
function getEnv @inject('env' env:string) {
  console.log(env);
}