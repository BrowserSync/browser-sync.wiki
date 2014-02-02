Whilst BrowserSync can be used directly from the Command-line - you will probably want to configure
each of your projects separately. You can acheive this by having a different `bs-config.js` file in the
root of each one.

###Step 1
To create a config file, move into your project directory (the root folder of your website) and run:

```shell
browser-sync init
```

###Step 2
Now you can open up the new config file & configure BrowserSync using the [options](https://github.com/shakyShane/browser-sync/wiki/options)

### Step 3
With all the configuration options set, you're ready to run this command (in the same dir as the `bs-config.js` file)
```bash
browser-sync
```