# 2017-02-08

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

#!/usr/bin/env bash
declare -a packages=('juggler' 'remoting' 'loopback')

# Change --require ../../test/ts-node to --require test/ts-node in /test/mocha.opts
# test.sh
# # !/usr/bin/env bash
# #
# # Simple script to manually run tests on all subpackages using multiple processes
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
#
# declare -a packages=('juggler' 'remoting' 'loopback')
#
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