groan - [WebSQL is disappearing soon](https://developer.chrome.com/blog/deprecating-web-sql/)- scheduled for removal in Chrome V119 (early November 2023).

## Options for replacement
Google and others offers lots of less than optimim suggestions:
* _indexedDB_ (no SQL)
* _sql.js_ (in-memory operation only) - transient - have to explicitly convert to another format every time you want to save to permanent storage, so very liable to loss through crashing.
* _absurd.js_ - using indexedDB as the permanent storage for sql.js. The name says it all.
* _sqlite3-wasm_ : web Assembly version of sqlite3.  This seems the only viable possibility to retain full function. By default it is also transient, although [use with OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API#origin_private_file_system) can make it permanent.

## Options for future direction

* Full support for current features: _sqlite3-wasm_ seems to be the only viable option to retain full features
* remove graphics and possibly gexf export - this would make _indexedDB_ viable.
* give up.

## Sqlite3-wasm
* intro by Google on [sqlite-wasm + OPFS](https://developer.chrome.com/blog/sqlite-wasm-in-the-browser-backed-by-the-origin-private-file-system/)
* There is a [Google blog on migration](https://developer.chrome.com/blog/from-web-sql-to-sqlite-wasm/]) but it is just about transferring your data rather than the code.
* [Documentation by SQLite.org](https://sqlite.org/wasm/doc/trunk/index.md).   The code developed here specifically uses [the oo1 API](https://sqlite.org/wasm/doc/trunk/api-oo1.md), so go there for the most useful docs.
* There is a lot of contradictory "advice" popping up, because the WASM concept seems to be focussed on code supplied by original web pages, rather than extensions.  For example, "wasm files must be loaded from a remote web server (that supports specific header options)", and "wasm files for an extension cannot be loaded from a remote server".
* a Worker thread is required for OPFS  operation.
* concurrent access is [regarded by sqlite as being somewhat flakey](https://sqlite.org/wasm/doc/trunk/persistence.md#opfs-locking).
##  Sqlite3-wasm in an Extension
* Some [discussion here](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/WsxV-5CqAko)
* V3 manifest blocks loading remote code (WASM library)
* you cannot create a worker from the content pages, only oner of the extension's pages
* you cannot load a Worker from the service worker (they are unrelated)
* example Whosum extension code linked from above discussion loads Worker from extension page:popup.  Also uses local storage for intermediate buffering
* Even a Chrome dev was suggesting (Feb 2023) using an offscreen document in the extension context, but was not sure if it would be viable. It then seems to have been permitted from V113.

It looks like I'll try sticking with the kludgy "results tab" for the moment.
### Apparent Bugs encountered
The following problems arose while trying to implement the sqlite-Wasm code.
* The _saveSql_ option to DB.exec() seems to always return the original string, and never with the bound parameters - a bit pointless for debugging.
* the OPFS _read()_ method under Chrome refuses to accept an ArrayBuffer type - must be a DataView, despite spec saying ArrayBuffer is suitable.