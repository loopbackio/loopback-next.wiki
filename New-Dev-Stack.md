For now this is a scratch pad to jot down notes as we are implementing/refactoring 4.x. This will likely evolve into actual documentation. For now its a way to keep track of details, pain points, pros/cons, etc of the new dev stack.

## New Stack

| Name        | Description                                                   |
|-------------|---------------------------------------------------------------|
| TypeScript  | Scalable JavaScript                                           |
| VS Code     | IDE / dev tooling platform                                    |
| Cucumber.js | BDD                                                           |
| Mocha       | Unit Tests                                                    |
| Lerna.js    | module development / monorepo management / release tooling    |
| Travis      | Main CI                                                       |
| appveyor    | potentially used for windows CI                               |
| ts-node     | TypeScript execution environment for node (no build required) |
| typings     | TypeScript Definition Manager                                 |


### VS Code

 - On MacOS 10.12 (Sierra) VS Code 1.8 crashes on startup for @ritch, had to install 1.9 (dev preview). [details in this issue](https://github.com/Microsoft/vscode/issues/18521)
 - Committing `.vscode/settings.json` and `.vscode/launch.json` means we can share useful editor settings.
 - Extensions to look at:
  - gherkin syntax highlighting
  - gherkin indent (makes writing gherkin much less painful)

### Cucumber

Basic module test structure:

```
/test
  /e2e
    /support
      /world.ts
    /features
     /app-startup
      /listen.feature
    /steps
      /listen.ts
  /int
   /support
   /features
  /unit
    /application.test.ts # mocha here?
    /support.ts
```

### Typings

The `typings` CLI is aliased at the root `loopback-next` package.json script. See the updated example below for how to use

```
# Install Typings CLI utility as part of the root package
cd loopback-next
npm install

# Search for definitions.
# note the `npm run` prefix
npm run typings search cucumber

# Find a definition by name.
npm run typings search --name react

# If you use the package as a module:
# Install non-global typings (defaults to "npm" source, configurable through `defaultSource` in `.typingsrc`).
npm run typings install debug --save

# If you use the package through `<script>`, it is part of the environment, or
# the module typings are not yet available, try searching and installing with `--global`:
npm run typings install dt~mocha --global --save

# If you need a specific commit from github.
npm run typings install d3=github:DefinitelyTyped/DefinitelyTyped/d3/d3.d.ts#1c05872e7811235f43780b8b596bfd26fe8e7760 --global --save

# Search and install by version.
npm run typings info env~node --versions
npm run typings install env~node@0.10 --global --save

# Install typings from a particular source (use `<source>~<name>` or `--source <source>`).
npm run typings install env~atom --global --save
npm run typings install bluebird --source npm --save
```

