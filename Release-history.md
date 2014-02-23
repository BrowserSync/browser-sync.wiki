Release notes for BrowserSync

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