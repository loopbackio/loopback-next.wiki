**Only developers with `admin` permissions can publish new releases**.

The process requires permissions to push directly to `master` branch, which is forbidden by default.

# Without new packages

```
npm run release
```

- For packages you don't want to publish, add `"private": true` in `package.json`
- Use any version number for private packages when prompted by Lerna
  - Nothing actually happens for packages marked as private (the output is wrong and a [known issue](https://github.com/lerna/lerna/issues/810))
- Using conventional commits, `lerna publish` will automatically generate a `CHANGELOG` for each package that has been updated. You can do a dry run to see the changelog using `lerna publish --skip-git --skip-npm`.

# With New packages

By default, npm publishes scoped packages with private access. There are two options to make a new scoped package with public access.

1. Add the following section to `package.json`:
```
  "publishConfig": {
    "access": "public"
  },
```

2. Explicitly publish the package with `--access=public`.
```
cd packages/new-package
npm publish --access=public
```

- New packages need to have access set to public for the initial publish
- For subsequent releases, you can simply `npm run release` as usual