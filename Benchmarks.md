# `async/await`

```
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

```md
## Node 7.5.0

file                                   time(ms)  memory(MB)
callbacks-baseline.js                       105       25.13
promises-bluebird.js                        211       46.78
promises-bluebird-await-typescript.js       671      102.58
promises-bluebird-await.js                  781      135.62

## Node 6.9.5

file                                   time(ms)  memory(MB)
callbacks-baseline.js                        96       25.07
promises-bluebird.js                        210       46.93
promises-bluebird-await-typescript.js       692      115.48

## Node 4.7.3

file                                   time(ms)  memory(MB)
callbacks-baseline.js                       211       36.59
promises-bluebird.js                        373       50.61
promises-bluebird-await-typescript.js      1854      181.18
```

Benchmark sources codes:
 - [promises-bluebird-await.js](https://github.com/strongloop-forks/bluebird/blob/async/await/benchmark/doxbee-sequential/promises-bluebird-await.js)
 - [promises-bluebird-await-typescript.ts](https://github.com/strongloop-forks/bluebird/blob/async/await/benchmark/doxbee-sequential/promises-bluebird-await-typescript.ts)
```