# 170208

/packages/loopback

```
time lerna run test --scope loopback // real 0m4.236s

// npm i -g mocha
// cd packages/loopback && npm i -D tsconfig-paths
time mocha --opts ../../test/mocha.opts test/**/*.ts // real 0m0.903s

```

/

```
time tsc // real 0m1.423s
time npm test // real 0m11.337s
```