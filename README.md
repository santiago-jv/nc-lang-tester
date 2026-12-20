# NC language tester

React interface for writing NC programs and submitting them to a compiler. The editor and submission logic live in `src/Pages/Programar.js`. The instructions view is in `src/Pages/Instrucciones.js`.

## Local development

Check the Axios endpoint in `Programar.js` before submitting code. Use a local instance of the `nc-language` compiler if the original deployment is unavailable.

```sh
npm ci
npm start
```

Run `npm run build` to check the production build locally.

Original frontend by @derekcantillo.
