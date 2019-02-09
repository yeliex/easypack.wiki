Options can be passed to easypack by many ways. 

You can pass directly by invoke easypack api, or use [configuration file](./Configuration) with `easypack-cli`.

### `entry`
The point or points to enter the application or library.
> type: `string | string[] | object { <key>: string | [string] }`
> 
> default: `{ index: src/index.js }`

*Notice*: 
- Do not support function type temporary
- Do not support [`Dynamic entry`](https://webpack.js.org/configuration/entry-context/#dynamic-entry) in webpack
#### Naming
If a string or array of strings is passed, the chunk is named **`index`**. If an object is passed, each key is the name of a chunk, and the value describes the entry point for the chunk. 

*Notice:*
- The default name is `index`, not `main` as webpack default.

### `context`
The base directory, an absolute path, for resolving entry points, output, and loaders from configuration.
> type: `string`
>
> default: `process.cwd()`

### `output`
The top-level `output` key contains set of options instructing easypack on how and where it should output your bundles, assets and anything else you bundle or load with `easypack`.
> type:`object`

*Notice:*
- `output` not completely equal with [`output in webpack`](https://webpack.js.org/configuration/output/), we do many compromises to complicate with different compilers.

#### `output.name`
> type: `string`
>
> default: `name.js`

#### `output.chunkFilename`
> type: `string`
>
> default: `chunk/name.js`
#### `output.styleFilename`
> type: `string`
>
> default: `name.css`
#### `output.htmlFilename`
> type: `string`
>
> default: `name.html`
#### `output.path`
> type: `string`
>
> default: `dist`
#### `output.publicPath`
> type: `string`
>
> default: `/`