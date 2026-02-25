1.  `bun install`
2.  `bun install ./bun-happy-bundle-1.0.0.tgz`
3.  Change `dependencies` section in `package.json` to look like this -

```
"dependencies": {
    "bun-happy-bundle": "1.0.0"
},
```

- This conveys that `bun-happy-bundle` was installed like a regular dependency from some NPM registry. Since, `bun-happy-bundle` isn't pushed to an actual NPM registry, using the local install and then change package.json workaround to mimic this behavior.

4. `bun pm pack`
