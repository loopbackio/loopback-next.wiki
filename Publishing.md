# Without new packages

```
lerna publish
```

- For packages you don't want to publish, add `"private": true` in `package.json`
- Use any version number for private packages when prompted by Lerna
  - Nothing actually happens for packages marked as private (the output is wrong and a [known issue](https://github.com/lerna/lerna/issues/810))

# With New packages

New packages need to have access set to public for the initial publish before Lerna understands what to do:

```
cd packages/new-package
npm publish --access=public
```

For subsequent releases, you can simply `lerna publish` as usual.