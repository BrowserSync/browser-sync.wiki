In order to support Single Page Applications Browsersync can be used with `connect-history-api-fallback` module as middleware.

See example below:

```js
historyApiFallback = require('connect-history-api-fallback')

server: {
  baseDir: "...",
  middleware: [ historyApiFallback() ]
}
```
With this configuration every URL will point to the home page of the application.

Based on https://github.com/BrowserSync/browser-sync/issues/204