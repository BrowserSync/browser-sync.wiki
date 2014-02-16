Release notes for BrowserSync

##0.5.8

* Upgraded http-proxy to > 1.0 (internal breaking changes).
* Added `startPath` [option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-startPath) to allow the auto-opened browser to point to a sub-dir.
* Added `scrollProportionally` [option](https://github.com/shakyShane/browser-sync/wiki/options#wiki-scrollProportionally) to allow scrollTop position to be synced instead.
(thanks to [@hugoBessaa](https://twitter.com/hugoBessaa))
* Removed the minified client script (removes a build step & easier to work with/hack on)
* Added versioning to client script to elimate any cache issues on upgrades