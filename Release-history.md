## NOTE: No longer updated, please see the auto-generated changelog https://github.com/shakyShane/browser-sync/blob/master/CHANGELOG.md

##1.3.0
* Added `https` [option](http://www.browsersync.io/docs/options/#option-https) to allow localhost development with SSL. Thanks to [@PaulKinlan](https://github.com/PaulKinlan) (only available for the built-in server for now. Proxy & Tunnel support coming soon) 
* Added namespaces to `files` option - used internally & by plugins.
* Better [Notify element](https://github.com/shakyShane/browser-sync-client/commit/5848a6def4fa04eed585b04cc3753c9d5394cff5) in the browser. Now uses `position:fixed` and does not modify the `<html>` element.
* [API method](http://www.browsersync.io/docs/api/api-notify) `.notify()` now accepts a timeout for specifying how long the browser will show it.
* Now uses an [updated middleware](https://github.com/shakyShane/resp-modifier/pull/1) for adding script tags which fixes file corruption on binaries - thanks to [@OverZealous](https://github.com/OverZealous)
* [Fixed a bug](https://github.com/shakyShane/browser-sync/commit/3102ba8c28e90bf25006a89f7127571cece8d7c7) that caused an error with `browser-sync init`
* Added `watchOptions` [option](http://www.browsersync.io/docs/options/#option-watchOptions) that allows configuration to be passed along to Gaze (such as `debounceDelay`, etc) - thanks to [@mbranch](https://github.com/mbranch)
* Changed the `open` [option](http://www.browsersync.io/docs/options/#option-open) - users can now choose whether to auto open localhost/external/tunnel url automatically 
* Removed `debounce` option as it's now handled directly via Gaze.

##1.2.1
* Added `.exit()` [method](http://www.browsersync.io/docs/api/#api-exit) for stopping servers, sockets, file-watchers and process.
* Added `server.routes` [option](http://www.browsersync.io/docs/options/#option-server) to simplify the common use-case `app.use("/path", connect.static("/new-path"));`
* Exposed the `connect` module & the `app` object to allow additional custom middlewares etc. Accessed through `instance.app` & `instance.connect` 
* Simplified Plugin & Hooks interfaces - examples, docs & official plugins coming soon.
* Added Windows CI build

##1.1.0 major release
* Now requires only a [single port](https://github.com/shakyShane/browser-sync/wiki/options-1.0#port) to run with all features.
* Browser Stack support added. Just use either the `localhost` or external IP provided by BrowserSync and all features will work.
* [Public URL](https://github.com/shakyShane/browser-sync/wiki/options-1.0#tunnel) support added. The `tunnel` option will setup a secure `localtunnel.me` connection for viewing your site.
* GulpJS support improved.
* Command-line usage improved.
* Console output reduced.
* `logLevel` [option](https://github.com/shakyShane/browser-sync/wiki/options-1.0#loglevel) allows greater control over console output
* Client-side bug fixes to stop devices 'going crazy' sometimes (events were being duplicated).
* Event management introduced that ensures only 1 devices is ever deemed an 'emitter' - making scroll sync much more reliable.


##0.9.1
* Changed the snippet to work in more situations fixes [#146](https://github.com/shakyShane/browser-sync/issues/146)
* Added `browser` [option](https://github.com/shakyShane/browser-sync/wiki/options#browser) to allow user to specify which browser/browsers are auto-opened.
* INTERNAL - Added `local` & remote urls in the options
* Changed console output to better explain 'local' and 'remotes'
* added `--xip` option to the command line to allow `127.0.0.1.xip.io` urls (for things like typekit)


##0.8.1
* Fixed a bug that stopped CSS being loaded into latest Firefox, fixes [#142](https://github.com/shakyShane/browser-sync/issues/142)
* Improved hostname rewriting in proxy request modifications, fixes [#138](https://github.com/shakyShane/browser-sync/issues/138)
* Now allows form-syncing to be [set selectively](https://github.com/shakyShane/browser-sync/blob/master/lib/default-config.js#L12-L15)

##0.8.0
* Added debounce option [option](https://github.com/shakyShane/browser-sync/wiki/options#debounce). Fixes [#134](https://github.com/shakyShane/browser-sync/issues/134). Thanks to [@CWSpear](https://github.com/CWSpear)
* Form Sync no longer needs ID's on elements. Fixes [#60](https://github.com/shakyShane/browser-sync/issues/60)
* Fixed problem with redirects in proxy mode - thanks to [@marek-saji](https://github.com/marek-saji)
* Added public `reload` method to improve [GulpJS integration](https://github.com/shakyShane/gulp-browser-sync)
* Added `scss` to auto-ignored files. Fixes [grunt-browser-sync/issues/47](https://github.com/shakyShane/grunt-browser-sync/issues/47)
* [Client script](https://github.com/shakyShane/browser-sync-client) completely re-written to use Browserify for build.
* `links` option in ghostMode renamed to `location` for consistency & disabled by default (as it's the number 1 cause of problems at the moment)

##0.7.4
* Added `logConnections` [option](https://github.com/shakyShane/browser-sync/wiki/options#logConnections) to allow the `Browser Connected` messages to be muted.
* Reverted a scroll PR on the client-side code that turned out to be a broken implementation.
* CLI now shows the help page if `start` or `init` commands are omitted
* Added minified/gzipped Socket.io client-side code.
* Added minified BrowserSync client-side code.

##0.7.3
* Added directory-listing middleware option to the built-in server. fixes [#106](https://github.com/shakyShane/browser-sync/issues/106)
* Reverted to a pre 0.9 release of socket.io to cure install issues. fixes [#75](https://github.com/shakyShane/browser-sync/issues/75)
* Added support for sub directories with the proxy. Useful for localhost setup eg: `proxy: "localhost/site1"`. fixes [#91](https://github.com/shakyShane/browser-sync/issues/91)

##0.7.2
* Re-introduced the `--config` option that allows custom paths to config files to be given on the command line. Fixes [#100](https://github.com/shakyShane/browser-sync/issues/100)
* Added plugin interface for the upcoming [control panel](https://github.com/shakyShane/browser-sync-control-panel), (preview it now
by visiting `http://<browser-sync-ip>:3001` after BrowserSync has started.
* Increased `z-index` value of notify Element. Fixes [#2](https://github.com/shakyShane/browser-sync-client/pull/2). Thanks to [@hugomrdias](https://github.com/hugomrdias)

##0.7.0 - includes **breaking changes**
* `debugInfo: false` will now completely mute all console output. fixes [#97](https://github.com/shakyShane/browser-sync/issues/97)
* You can now specify [multiple base directories](https://github.com/shakyShane/browser-sync/wiki/options#wiki-server) to serve files from when using the server. fixes [#83](https://github.com/shakyShane/browser-sync/issues/97)
* Custom middleware can now be added to the [server option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-server). fixes [grunt-browser-sync #11](https://github.com/shakyShane/grunt-browser-sync/issues/11)
* Added support for services such as [http://xip.io/](http://xip.io/) through the new `hostnameSuffix` [option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-hostnameSuffix).
* `/client/browser-sync-client.js` now always resolves to the latest installed version of the client script. This help people who save the snippet to file. fixes [#82](https://github.com/shakyShane/browser-sync/issues/82)
* File watching accuracy for people using ruby + sass is greatly improved (fouc eliminated now :) ).
* Scroll position now saved as a cookie instead of URL (thanks to [@faergeek](https://github.com/faergeek))
* Added plugin interface for some of the internals - making it easier to extend/consume BrowserSync.
* **BREAKING CHANGE** - `proxy` [option simplified](https://github.com/shakyShane/browser-sync/wiki/options#wiki-proxy). It's now as simple as `proxy: "localhost:8000"`
* **BREAKING CHANGE** - [Command line usage](https://github.com/shakyShane/browser-sync/wiki/Command-line-only) now requires commands to be prefixed with `start`.
* **BREAKING CHANGE** - `.init()` no longer returns the event emitter directly. See the [API Docs](https://github.com/shakyShane/browser-sync/wiki/api#wiki-api).
* `.init()` now accepts a callback with full access the BrowserSync Object. See the [API Docs](https://github.com/shakyShane/browser-sync/wiki/api#wiki-api).


##0.6.2
* **Critical** - Fixed a bug that was introduced in `0.6.1` where modifying response data with both Proxy & Server options would quit after first chunk.
fixes: [#36](https://github.com/shakyShane/grunt-browser-sync/issues/36) & [#87](https://github.com/shakyShane/browser-sync/pull/87)
* Merged PR [#88](https://github.com/shakyShane/browser-sync/pull/88) to check if the notify option was disabled before trying to displaying it. Thanks to [@falzhobel](https://github.com/falzhobel)
* Merged PR [#85](https://github.com/shakyShane/browser-sync/pull/85) to ensure the notify elem can be re-created if an app wipes it out. Thanks to [@hugomrdias](https://github.com/hugomrdias)

##0.6.1

* Page reloads no longer jump back to the top (scroll position saved in query string) fixes [#80](https://github.com/shakyShane/browser-sync/issues/80).
* Now uses a version of connect-livereload middleware to make script-injecting more robust.
* Added in-browser notification when a browser is 'connected'.
* Fixed a bug that stopped scripts being injected into pages with query strings. fixes [#35](https://github.com/shakyShane/grunt-browser-sync/issues/35)
* Added IE 7 & 8 specific middleware to deal with them not sending `html` in their `accept` header
* All sync actions now only check the URL path. fixes [#78](https://github.com/shakyShane/browser-sync/issues/78)


##0.6.0

* Upgraded [cl-strings](https://github.com/shakyShane/cl-strings) to deal with [#73](https://github.com/shakyShane/browser-sync/issues/73)
(now uses chalk) - thanks to [@jas](https://github.com/jas)
* added `.map` to auto-excluded files (deals with chrome automatically requesting .map fils when devtools are open)


##0.5.8

* Upgraded http-proxy to > 1.0 (internal breaking changes).
* Added `startPath` [option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-startPath) to allow the auto-opened browser to point to a sub-dir.
* Added `scrollProportionally` [option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-scrollProportionally) to allow scrollTop position to be synced instead.
(thanks to [@hugoBessaa](https://twitter.com/hugoBessaa))
* Removed the minified client script (removes a build step & easier to work with/hack on)
* Added versioning to client script to elimate any cache issues on upgrades