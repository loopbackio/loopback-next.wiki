[Page Logo]

[Build passing badges][Coverage 100% badge][![Gitter](https://img.shields.io/gitter/room/nwjs/nw.js.svg)](https://gitter.im/strongloop/loopback)

The pitch. What is loopback, what does it do, what types of problems does it solve.
clear description of what the project is/does

# Installation

> May separate out sections for windows/linux/mac, but hopefully can remain the same.

Make sure you have the following installed:

- [Node.js](https://nodejs.org) >= 7.0.0
- [TypeScript](https://www.typescriptlang.org/) >= 2.0.0 `npm i -g typescript`
- [TypeScript Node](https://github.com/TypeStrong/ts-node) >= 3.0.0 `npm i -g ts-node`

Then:

```
# install loopback-next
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

[gif with simple CLI usage?]

- lb app
- lb controller
- end with curl for server status/health endpoint which comes OOB

For more examples of CLI-usage, see [link out to CLI-usage description page on loopback.io]. That page contains:

```
`lb` or `lb -h` - Help for all the top level commands

[Picture of top level usage list]

`lb app -h` - Help for specific commands

[Picture of app level usage list]
```

# Docs

- Tutorials and examples - Link to other tutorials and examples
- Official Docs - Link out to LoopBack.io
- API docs - Link out to apidocs.loopback.io/v4[/en]

# Team

- Core members/leads
- Link to all internal members on loopback.io
- Link to key community contributors page on loopback.io

# Contributing

- Link to contributing guidelines/overview
- Join the team link/contribute yourself link

# License

MIT - Maybe link to /LICENSE