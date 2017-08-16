## Persisting Data with Legacy Juggler

### Installation
Legacy juggler support has been enabled in `loopback-next` and can be imported from the `@loopback/repository` package. In order to do this, save `@loopback/repository` dependency in your application, and import` juggler` from it:
```javascript
import {juggler, DataSourceConstructor} from '@loopback/repository/';
```
You can then install your favourite connector by saving it as part of your application dependencies. 

### Datasource Configuration
You can define a DataSource using legacy Juggler in your LoopBack Next app as follows:
1. Import `DataSourceConstructor` from `legacy-juggler-bridge` as shown above.
2. Define a `model` property for your repository of type ModelBase
```javascript
export class AccountRepository {
model: juggler.ModelBase
```
3. Create a new instance of `DataSourceConstructor` with your configuration object:
```javascript
export class AccountRepository {
  model: juggler.ModelBase

  constructor() {
    const ds = new DataSourceConstructor({
      connector: 'mysql',
      host: 'localhost',
      port: 3306,
      database: 'test',
      password: 'pass',
      user: 'root',
});
```
4. Call `createModel` method on your `DataSourceConstructor` instance and assign it to your `model` property:
```javascript
this.model = ds.createModel('Account', modelDefinition.properties, {});
```

### Controller Configuration
Once your DataSource is defined for your repository, all the CRUD methods you call in your repository will use Juggler and your connector's methods unless you overwrite them. In your controller, you will need to define a repository property and create a new instance of the repository you configured your DataSource for in the constructor of your controller class as follows:
```javascript
export class AccountController {
  repository: AccountRepository;

  constructor() {
    this.repository = new AccountRepository();
  }
}
```

### Defining CRUD methods for your application
When you want to define new CRUD methods for your application, you will need to modify the API Definitions and their corresponding methods in your controller. Here are examples of some basic CRUD methods:
1. Create API Definition:
```javascript
   '/accounts/create': {
      post: {
        'x-operation-name': 'createAccount',
        parameters: [
          {
            name: 'accountInstance',
            in: 'body',
            description: 'The account instance to create.',
            required: true,
            type: 'object'
          },
        ],
        responses: {
          200: {
            schema: {
              accountInstance: "#/definitions/Account"
            },
          },
        },
      },
}
```
Create Controller method:
```javascript
 async createAccount(accountInstance) {
    return await this.repository.create(accountInstance);
}
```
2. Find API Definition:
```javascript
   '/accounts': {
      get: {
        'x-operation-name': 'getAccount',
        parameters: [
          {
            name: 'filter',
            in: 'query',
            description: 'The criteria used to narrow down the number of accounts returned.',
            required: false,
            type: 'object'
          }
        ],
        responses: {
          200: {
            schema: {
              type: 'array',
              items: '#/definitions/Account'
            },
          },
        },
      },
},
```
Find Controller method:
```javascript
  async getAccount(filter) {
    return await this.repository.find(JSON.parse(filter));
}
```
3. Update API Definition:
```javascript
   '/accounts/update': {
      post: {
        'x-operation-name': 'updateAccount',
        parameters: [
          {
            name: 'where',
            in: 'query',
            description: 'The criteria used to narrow down the number of accounts returned.',
            required: true,
            type: 'object'
          },
         {
            name: 'data',
            in: 'body',
            description: 'An object of model property name/value pairs',
            required: true,
            type: 'object'
          }
        ],
        responses: {
          200: {
            schema: {
              type: 'object',
              description: 'update information',
              properties: {
                count: {
                  type: 'number',
                  description: 'number of records updated'
                }
              }
            },
          },
        },
      }
},
```
Update Controller method:
```javascript
  async updateAccount(where, data) {
    return await this.repository.update(JSON.parse(where), data);
}
```

Please See [Testing Your Application](https://github.com/strongloop/loopback-next/wiki/Testing-Your-Application) section in order to set up and write unit, acceptance, and integration tests for your application.

## Persisting Data without Juggler [Using MySQL database]
LoopBack Next gives you the flexibility to create your own custom Datasources which utilize your own custom connector for your favourite back end database. You can then fine tune your CRUD methods to your liking.

### Steps to create your own concrete DataSource
1. Implement the `CrudConnector` interface from `@loopback/repository` package. [Here is one way to do it](https://github.com/strongloop/loopback-next-example/blob/validate-repo-without-juggler/services/accountsansjuggler/repositories/account/datasources/mysqlds.ts#L14-#L100)
2. Implement the `DataSource` interface from `@loopback/repository`. In order to implement the `DataSource` interface, you would need to give it a name, supply your custom connector class created in Step 1), and instantiate it.
```javascript
export class MySQLDs implements DataSource {
  name: 'mysqlDs'
  connector: MySqlConn
  settings: Object

  constructor() {
      this.settings = require('./mysql.json'); //connection configuration
      this.connector = new MySqlConn(this.settings);
  }
}
```
3. Extend `CrudRepositoryImpl` class from `@loopback/repository` and supply your custom DataSource and model to it.
```javascript
import { CrudRepositoryImpl } from 'loopback-next/packages/repository';
import { MySQLDs } from './datasources/mysqlds';
import { Account } from './models/Account';

export class newRepository extends CrudRepositoryImpl<Account, string> {
  constructor() {
    let ds = new MySQLDs();
    super(ds, Account);
  }
}
```
You can override the functions it provides, which ultimately call on your connector's implementation of them, or write new ones.

### Controller configuration (wire up your new DataSource to your controller)
This step is essentially the same as [above](https://github.com/strongloop/loopback-next/wiki/Persisting-Data-with-Repositories#controller-configuration), but can also be done as follows using DI:
1. Bind instance of your repository to a certain key in your application class
```javascript
class AccountMicroservice extends Application {
  private _startTime: Date;

  constructor() {
    super();
    const app = this;
    app.controller(AccountController);
    app.bind('repositories.account').toClass(accountRepository);
```
2. Inject the bound instance into the repository property of your controller. `inject` can be imported from `@loopback/context`.
```javascript
export class AccountController {
  @inject('repositories.account') private repository: newRepository;
```

### Example custom connector CRUD methods
Here is an example of a `find` function which uses the node-js `mysql` driver to retrieve all the rows that match a particular filter for a model instance.
```javascript
  public find(
    modelClass: Class<Entity>,
    filter: Filter,
    options: Options
  ): Promise<EntityData[]> {
    let self = this;
    let sqlStmt = "SELECT * FROM " + modelClass.name;
    if (filter.where) {
      let sql = "?? = ?";
      let formattedSql = "";
      for (var key in filter.where) {
        formattedSql = mysql.format(sql, [key, filter.where[key]]);
      }
      sqlStmt += " WHERE " + formattedSql;
    }
    debug("Find ", sqlStmt);
    return new Promise<Account[]>(function(resolve, reject) {
      self.connection.query(sqlStmt, function(err: any, results: Account[]) {
        if (err !== null) return reject(err);
        resolve(results);
      });
    });
  }
```
