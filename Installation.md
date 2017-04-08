> WORK IN PROGRESS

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