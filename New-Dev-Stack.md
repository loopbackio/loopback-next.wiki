For now this is a scratch pad to jot down notes as we are implementing/refactoring 4.x. This will likely evolve into actual documentation. For now its a way to keep track of details, pain points, pros/cons, etc of the new dev stack.

## New Stack

| Name        | Description                                                   |
|-------------|---------------------------------------------------------------|
| TypeScript  | Scalable JavaScript                                           |
| VS Code     | IDE / dev tooling platform                                    |
| Gherkin     | Feature description                                           |
| Mocha       | Test runner for both black/white-box tests                    |
| Chai+friends| Assertion library for both black/white-box tests              |
| Lerna.js    | module development / monorepo management / release tooling    |
| Travis      | Main CI                                                       |
| ts-node     | TypeScript execution environment for node (no build required) |
| typings     | TypeScript Definition Manager                                 |

## Considerations

Candidate|Description
---|---
https://greenkeeper.io/|Keeping packages up to date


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
  /integration
   /support
   /features
  /unit
    /application.test.ts # mocha here?
    /support.ts
```

### TypeScript Definitions

```
# just install the @types def package
npm install --save-dev @types/node
```

