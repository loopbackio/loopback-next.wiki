
```js
// Flavor 0
import {Inject, Injectable} from 'iversify';
import {Controller, Collection} from 'loopback';
import {Customer} from 'models/customers';
import {Setting} from 'models/customers/settings';

@Controller
export class CustomerController {
  @Collection
  private customers : Collection<Customer>;

  @Collection
  private settings : Collection<Setting>;

  public async getCustomerProfile(@customerId cid : string) : Customer {
    let customer = new Customer(await this.customers.findById(cid));
    // note: *** => we can call controller methods like a normal method <= ***
    customer.settings = await this.getSettingsForCustomer(cid);
    return customer;
  }

  public async getSettingsForCustomer(@customerId cid : string) {
    return this.settings.find({where: {customerId: cid}});
  }

  public async getAllCustomers(limit : number) : Collection<Customer> {
    return this.customers.limit(limit);
  }
}

function customerId() {
  return (desc) => {
    return inject('customerId')(desc);
  }
}
```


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