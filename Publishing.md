# Without new packages

```
./node_modules/.bin/lerna publish --cd-version=prerelease --preid=alpha
```

- For packages you don't want to publish, add `"private": true` in `package.json`
- Use any version number for private packages when prompted by Lerna
  - Nothing actually happens for packages marked as private (the output is wrong and a [known issue](https://github.com/lerna/lerna/issues/810))
- Using conventional commits, `lerna publish` will automatically generate a `CHANGELOG` for each package that has been updated. You can do a dry run to see the changelog using `lerna publish --skip-git --skip-npm`.

# With New packages

```
cd packages/new-package
npm publish --access=public
```

- New packages need to have access set to public for the initial publish
- For subsequent releases, you can simply `lerna publish` as usual