```
// Flavor 1

module.exports = function(ctx) {
  class MyController {
    getCustomers() {
      ctx.get('req.userId');
      ctx.get('repository:Customer').find(...);
    }
  }
  return MyController;
}

// Flavor 2

module.exports = MyController;

class MyController {
  constructor(ctx) {
    this.ctx = ctx;
  }

  getCustomers() {
    this.ctx.get('req.userId');
    this.ctx.get('repository:Customer').find(...);
  }
}

// Flavor 3 (TS with DI)

module.exports = MyController;

@Injectable
class MyController {
  @Repository(Customer)
  private repo;
  
  constructor(public @Inject('req.userId') userId: string) {
  }

  getCustomerProfile(@PathParam('userId') userId: ...) {
    repo.find(...)
  }
}

// Flavor 4 ES6
class MyController {

}

Decorator.decorate(MyController, ...);
Decorator.decorate()
```