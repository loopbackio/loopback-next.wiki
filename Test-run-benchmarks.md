# 170208

/packages/loopback

```
time lerna run test --scope loopback
// real 0m4.236s

time npm test
// real	0m3.670s

// npm i -g mocha && cd packages/loopback && npm i -D tsconfig-paths
time (mocha --opts ../../test/mocha.opts test/unit/**/*.ts && mocha --opts ../../test/mocha.opts test/integration/**/*.ts && mocha --opts ../../test/mocha.opts test/acceptance/**/*.ts)
// real 0m2.006s
```

/

```
time lerna run test
// real 0m8.046s

time npm test (without `"posttest": "npm run lint"`)
// real 0m8.085s