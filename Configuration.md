*Easypack* works on non-configuration building, this means you can build a package that adaptive most common requirement.

Of course easypack can be configured! We provide `.packrc` and `.pack.js` like many other tools: ESLint(`.eslintrc`), Prettier(`prettierrc `).

All Easypack API [options](./Options) are allowed.

## How to choose
- You want to programmatically create the configuration?
| `.pack.js` if for you
- You have a static configuration that only applies to your simple single package?
| `.packrc` is for you
- What we recommend
| `.packrc` is first choice

## Examples
### `.packrc`
```yaml
target: bundle
entry:
    index: src/index.js
dev:
    port: 8080
```

### `.pack.js`
```js
module.exports = {
    target: 'bundle',
    ...
};

// OR
module.exports = () => {
    return {
        ...
    }
}
```

## Overrides
For some special requirement, you may want to modify the configuration for the compiler easypack using, such as `webpack`, `babel`, `rollup` and so on.

### `[options.overrides](/Options/overrides)`
You can modify overrides file path by `options.overrides`. 

For example, if `options.target === 'bundle'`, easypack use `webpack` to build, so you can just modify webpack options in your `overrides.js` file.

```js
// overrides.js
module.exports = (webpackConfig, options) => {
    if(options.env === 'development') {
        // ...
    }
    return webpackConfig;
};
```