# Project maintenance and contributin

## Project Setup

```sh
npm install
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## Publish

Once you've made the desired changes:

```
$ npm version [major|minor|patch]
$ npm run build
$ npm run build:bundle
$ npm publish --access public
```

The first build commands runs the TypeScript compiler.
The second one bundles the results of the previous steps into a ESM-format module index.esm.js.

### NPM
https://www.npmjs.com/package/@gcorevideo/rtckit
