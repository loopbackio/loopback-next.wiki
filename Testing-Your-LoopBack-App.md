Goals for testing / DI design:

 - Simple to understand for junior developers
 - No need to understand the inner workings of the DI framework to define / use deps
 - Easily create / generate / write API tests


TODO:

 - Define initial documentation for "how to test loopback next apps"


```ts
// loopback/src/TestClient.ts
export class TestClient {
  constructor(@inject(Application) app : Application) {

  }
}

// Define the fixture app for specific cases
import {Application, Server} from 'loopback';
import {UserController, HealthController} from './controllers';

export class CodeHubApplication extends Application {
  constructor() {
    super();

    const app = this;
    app.controller(UserController);

    app.bind('userId').to(42);

    app.bind('servers.http.enabled').to(true);
    app.bind('servers.https.enabled').to(true);
  }

  private _startTime : Date;

  async start() {
    this._startTime = new Date();
    const server = new Server();
    server.bind('applications.code-hub').to(this);
    return server.start();
  }

  info() {
    return {
      uptime: Date.now() - this._startTime.getTime(),
    };
  }
}




// tests/int/HelloController.test.ts


export class HelloControllerTestSuite {
  constructor(
    @inject(TestClient) public client : TestClient,
  ) {
    const request = this.client.get('/hello');
    describe('HelloController', () => {
      describe('GET /hello', () => {
        const client;
        const app;
        it('should return the right message', () => {
          request.query.msg = 'hello';
          const response = await request.send();
          expect(response.body.msg).to.eql('hello world');
        });
      })
    })
  }
}


// js

const suite = module.exports = function(request) {
  describe('HelloController', () => {
    describe('GET /hello', () => {
      const client;
      const app;
      it('should return the right message', () => {
        request.query.msg = 'hello';
        const response = await request.send();
        expect(response.body.msg).to.eql('hello world');
      });
    })
  })
}
suite.dependencies = [Client];
```