# 170208

/

```
time tsc // real 0m1.423s
time npm test // real 0m11.337s
```

/packages/loopback

```
// npm i -g mocha
// npm i tsconfig-paths
time mocha --opts ../../test/mocha.opts test/**/*.ts // real 0m0.903s
lerna run test --scope loopback // real	0m4.715s
```

ignore .d files in mocha.opts

```
// mocha.opts + test/**/!(.d).ts
lerna run test // real 0m8.672s
```