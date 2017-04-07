[Page Logo]

[Build passing badges][Coverage 100% badge][![Gitter](https://img.shields.io/gitter/room/nwjs/nw.js.svg)](https://gitter.im/strongloop/loopback)

LoopBack makes it easy to build modern applications that require complex integrations.

 - Fast, small, extensible core
 - Generate real APIs with a single command
 - Define your data and endpoints with OpenAPI 
 - No maintaining generated code

# Installation

Make sure you have the following installed:

- [Node.js](https://nodejs.org) >= 7.0.0
- [TypeScript](https://www.typescriptlang.org/) >= 2.0.0 `npm i -g typescript`
- [TypeScript Node](https://github.com/TypeStrong/ts-node) >= 3.0.0 `npm i -g ts-node`

Then:

```
# install loopback-next dev version
git clone https://github.com/strongloop/loopback-next
cd loopback-next
npm i
npm i -g lerna
lerna bootstrap
npm link
```

If you want to try out `loopback-next` in your own project:

```
cd ..
mkdir my-project
cd my-project
npm link loopback-next
# start coding up your project as you would any other Node/TypeScript project
# ie. code up your index.ts file (with Applications, Servers, etc)
ts-node index.ts
```

- Link to getting-started tutorial (which may very well be loopback-next-example)
- For a working project we're using to drive features, see loopback-next-example.

If you want to try out our working sample project:

```
# install loopback-next-example
cd ..
git clone https://github.com/strongloop/loopback-next-example
cd loopback-next-example
ts-node index.ts
```

# Usage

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

# Docs

- Tutorials and examples - Link to other tutorials and examples
- Official Docs - Link out to LoopBack.io
- API docs - Link out to apidocs.loopback.io/v4[/en]

# Team

<h4 style="display: inline-block; width: 200px;"><a href="">Ritchie Martori<br /><img src="https://avatars2.githubusercontent.com/u/462228?v=3&s=60"></a></h4>
<h4 style="display: inline-block; width: 200px;"><a href="">Raymond Feng<br /><img src="https://avatars0.githubusercontent.com/u/540892?v=3&s=60"></a></h4>
<h4 style="display: inline-block; width: 200px;"><a href="">Miroslav Bajtos<br /><img src="https://avatars2.githubusercontent.com/u/1140553?v=3&s=60"></a></h4>
<h4 style="display: inline-block; width: 200px;"><a href="">Rand McKinney<br /><img src="https://avatars2.githubusercontent.com/u/2925364?v=3&s=60"></a></h4>
<h4 style="display: inline-block; width: 200px;"><a href="">Simon Ho<br /><img src="https://avatars1.githubusercontent.com/u/1617364?v=3&s=60"></a></h4>


# Contributing

- [Guidelines](http://loopback.io/doc/en/lb4/Contributing.html)
- [Join the team](http://loopback.io/doc/en/lb4/Contributing.html)

# License

[MIT](https://github.com/strongloop/loopback-next/blob/master/LICENSE)