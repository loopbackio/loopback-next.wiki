The implementation of API endpoints.

# GET /greet in a custom HelloWorld controller

```
class HelloWorldController extend Controller {
  @get('/greet')
  greet() {
    return 'hello world';
  }
}
```

---

- MVC Controller (returns views)
- REST Controller (returns data)
  - Templatized Controllers
    - CRUDController (Controller + CRUDRepository (Model + DataSource))
    - KVController (Controller + KVRepository (Model + DataSource))
    - ModelController (Controller backed by a legacy LoopBack Model class)?

What about other protocols such as gRPC or MQTT?

In Loopback (2.x/3.x), models were responsible for both accessing data in other systems (databases, SOAP services, etc.) and providing the application's external REST API. This made it easy to quickly build a REST interface for an existing database, but difficult to customize the REST API and fine-tune it to the needs of application clients.

LoopBack v4 is moving to the well-known Model-(View-)Controller pattern, where the code responsible for data access and manipulation is separated from the code responsible for implementing the REST API.

So again, what's a `Controller`? 

A `Controller` is an ES6/TypeScript class that provides implementation of operations defined by application's REST API (see the next section). It implements application's business logic and acts as a bridge between the HTTP/REST API and Domain/Database models.

#### Example

```ts
export class UserController {
  public async getUserByName(username: string): Promise<UserResponse> {
    const users = new UserRepository();
    const user = await users.findOne({where: {username: username}});
    if (!user) {
      throw createHttpError.NotFound(`User ${username} not found.`);
    }
    return new UserResponse(user);
  }
}
```

The code provides a `UserController` class that implements a single operation `getUserByName`.

---

Next: [[Service]]