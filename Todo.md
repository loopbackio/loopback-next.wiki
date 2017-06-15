```
// ====== LoopBack Core (getting started)

// hello world
app.sequence(sequence => sequence.send('hello world'))

// introduce fundamentals
 - getting things from the context

// simplest way first
function greet(ctx) {
  return `hello ${ctx.getSync('request.param.name')}`;
}
app.sequence((sequence, ctx) => {
  const result = greet(ctx)
  sequence.send(result)
})

// class way + DI
function greet(name) {
  return `hello ${name}`;
}
class MySequence extends Sequence {
  constructor(@inject('request') request) {
    this.request = request;
  }
  run() {
    const name = this.request.params.name;
    const result = greet(name);
    sequence.send(result);
  }
}

// custom routing
function helloWorld(ctx) {
  return 'hello world';
}
app.get('/greet', ctx => `hello ${ctx.getSync('request.param.name')}`)
app.get('/', helloWorld)
app.sequence((sequence, ctx) => {
  const route = sequence.findRoute(ctx);
  const result = sequence.invoke(route);
  sequence.send(result);
});

// controllers
// class based controllers with dependency injection
class MyCtrl {
  constructor(public @inject('request') request) {}
  @get('/greet')
  greet() {
    return `hello, ${this.request.params.name}`;
  }
}

// composing controllers
class MyCtrl {
  @get('/greet')

  @inject(BarController)
  bar : BarController
  greet(name) {
    this.bar.transform()
  }
}

// ===== Components

// hello world
// using components
// organizing your app as components
// writing components

// ===== API Defs

// hello world
// api definitions
// with controllers
// app wide api definitions

// ===== Services

// hello world
// writing a simple service
// calling another api
// etc

// ===== Repositories

// hello world
// data sources + connectors
// repositories
// model
```