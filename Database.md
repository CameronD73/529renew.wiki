# database format
The database is an [sqlite3 database](https://www.sqlite.org/index.html), accessed via the [WebSql API](https://www.w3.org/TR/webdatabase/).
This is deprecated (and was never adopted as a web standard) but is supported by at least Chromium and Webkit-based browsers for the time being.
Supposedly this will last "while there is active use of it". Given that the "replacement" IndexedDB offers no SQL, and the current code makes significant use of SQL, it would be a major reprogramming effort to convert to IndexedDB.

# Manifest Version 2 program structure
The background page of the extension provides the database access point. Content pages and extension pages pass messages to the background page, which does the database operation and then uses the callback to return the result (if any)

# Manifest Version 3 issues

# proposed schema changes for V3
