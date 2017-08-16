# async/await


I extended Bluebird's [DoxBee sequential](http://bluebirdjs.com/docs/contribute.html#1.-doxbee-sequential) benchmark with two new scenarios:
 
  1. Bluebird promises + native async/await (Node 7+ only)
  2. Bluebird promises + async/await transpiled via TypeScript
 
TL;DR:

async/await implementation in TypeScript is 

 - 5x slower than raw Promises on Node 4.x
 - 3.3x slower on Node 6.x
 - 3.2x slower on Node 7.x
 
Also Bluebird promises are about 2x slower than callbacks in this particular benchmark.

Full data:

## Node 7.5.0

```
file                                   time(ms)  memory(MB)
callbacks-baseline.js                       105       25.13
promises-bluebird.js                        211       46.78
promises-bluebird-await-typescript.js       671      102.58
promises-bluebird-await.js                  781      135.62
```

## Node 6.9.5

```
file                                   time(ms)  memory(MB)
callbacks-baseline.js                        96       25.07
promises-bluebird.js                        210       46.93
promises-bluebird-await-typescript.js       692      115.48
```
## Node 4.7.3

```
file                                   time(ms)  memory(MB)
callbacks-baseline.js                       211       36.59
promises-bluebird.js                        373       50.61
promises-bluebird-await-typescript.js      1854      181.18
```

Benchmark sources codes:
 - [promises-bluebird-await.js](https://github.com/strongloop-forks/bluebird/blob/async/await/benchmark/doxbee-sequential/promises-bluebird-await.js)
 - [promises-bluebird-await-typescript.ts](https://github.com/strongloop-forks/bluebird/blob/async/await/benchmark/doxbee-sequential/promises-bluebird-await-typescript.ts)


# Test run times

## 2017-02-08

Run from `/packages/loopback`

```
time lerna run test --scope loopback
# real 0m4.236s

time npm test
# real 0m3.670s

# npm i -g mocha && npm i -D tsconfig-paths
time (mocha --opts ../../test/mocha.opts 'test/unit/**/*.ts' && mocha --opts ../../test/mocha.opts 'test/integration/**/*.ts' && mocha --opts ../../test/mocha.opts 'test/acceptance/**/*.ts')
# real 0m2.006s

# npm i -g mocha && npm i -D tsconfig-paths
time (mocha --opts ../../test/mocha.opts 'test/unit/**/*.ts' 'test/integration/**/*.ts' 'test/acceptance/**/*.ts')
# real 0m0.902s

# npm i -g mocha && cd packages/loopback && npm i -D tsconfig-paths
time mocha --opts ../../test/mocha.opts 'test/**/*.ts'
# real 0m0.905s
```

Run from `/`

```
time lerna run test
# real 0m8.046s

time npm test # without linting
# real 0m8.085s

# Change --require ../../test/ts-node to --require test/ts-node in /test/mocha.opts
# test.sh
# #!/usr/bin/env bash
# #
# # Simple script to manually run tests on all subpackages using multiple processes
# declare -a packages=('juggler' 'remoting' 'loopback')
# for p in "${packages[@]}"; do
#   echo $p
#   mocha --opts test/mocha.opts "packages/$p/test/unit/**/*.ts" && \
#   mocha --opts test/mocha.opts "packages/$p/test/integration/**/*.ts" && \
#   mocha --opts test/mocha.opts "packages/$p/test/acceptance/**/*.ts"
# done
time test.sh
# real 0m5.172s

# Change --require ../../test/ts-node to --require test/ts-node in /test/mocha.opts
# test.sh
# # !/usr/bin/env bash
# #
# # Simple script to manually run tests on all subpackages in a single process
# declare -a packages=('juggler' 'remoting' 'loopback')
# for p in "${packages[@]}"; do
#   echo $p
#   mocha --opts test/mocha.opts "packages/$p/test/unit/**/*.ts" \
#     "packages/$p/test/integration/**/*.ts" \
#     "packages/$p/test/acceptance/**/*.ts"
# done
time test.sh
# real 0m2.069s

time mocha --opts test/mocha.opts 'packages/**/test/**/*.ts'
# real 0m0.989s
```