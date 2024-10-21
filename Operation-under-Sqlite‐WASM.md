The conversion from WebSQL to Sqlite-WASM was anything but trivial, as the restrictions imposed by each module meant a simple translation layer was not possible.
WebSQL is entirely asynschronous. WASM calls are synchronous, but the process is made asynch by forcing wasm to run in a worker.
But workers cannot use callbacks to non-worker code, so we need a system of forward and return messages.

This documentation summarises the message passing process just for my benefit.  **It is _very_ incomplete**

The __Results Tab__ handles message passing to and from the DB worker.

# Main Page (DNA Relatives)
The Gather-529 button updates the DB with content of DNA matches.

The main content code attached to the relatives list is in _scan_relatives.js_

It apparently has to reload the entire list (1500) from the Ajax call as this js code cannot access the original download.
The callback fill_relative_details() is made when download completed.
This fills a relativesMap with data indexed by the UID, including data which has not been allowed for in the DB.

## Gather-529
This button will store any useful data in DB
1. pass message "process_relatives" to results tab, with relatives data (It was a Map, but that cannot be passed across messages, so done as array)
1. forward same message to DBworker.
1. in worker.js, "process_relatives" message passes args to DBwasm.processRelatives()
1. in dbcode.js,
*  inserts(ignore) profile if a new one is found
* inserts(ignore) idalias table with name and date of the profile person.
* for each relative, 
  * inserts(ignore) alias table
  * inserts(ignore) DNArelatives  table with side, notes
  * if DNArelatives entry already exists then side, notes are updated if they were previously emepty
  * insert(ignore) DNAmatches summary between profile and relative (pct chared, cM, n segs)
returns a count of updates

# DNA Match page
These pages have /profile/xxxx in the url, so they are sometimes referred to as profile pages,
however the term "profile" should be reserved for the DNA testers that are managed by this account.
These pages are for a relative who matches the specified profile person.

The main content code attached to the relative profile page  is in _save_sesegments.js_ (even though there are no segments atm)

## Match page startup
When the page code is loaded and run, it extracts the profile and Match UID and name and then
* sends a _"get_ICW_prelude"_ message to the results tab.
* this passes details to the DB worker with the same message code
* the worker calls DBwasm.getICWPrelude()
* DBwasm.getICWPrelude does the following using profileID and matchID 
  * updates new profiles
  * get table of all in DNAmatch who match the profileID
  * get table of all in DNAmatch who match the matchID
  * get all entries in ICWsets between profile, match and 3rd person.
  * returns the 3 tables
* the worker then passes a message type _"ICWPrelude_return"_ with the those tables from the DB lookup
* it send a message back to the originating page, read by the _save_segments_ code
* the return tables are is applied into the profileMatchesMap, matchMatchesMap, and sharedSegMapMap

## Run Triangulation
At this stage (2024) there are no triangulations, so it is really just collecting ICW data.

* get extra data from match - this includes maternal and paternal haplogroups
  * update haplogroup info
* get the list of 10