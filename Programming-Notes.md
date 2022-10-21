# triangulation sequence
The process is so convoluted that I have to make these notes to remind myself..
Code refers to three people:
1. Profile person (you or somebody's whose kit you manage)
1. Match person - the DNA relative at the top of the page
1. relative_in_common. - the other testers who are ICW the first two.

## Initiation
It starts in the content script _save_segments.js_ with a click on the _tr_el_ button.
1. saves status of shift and Alt keys.
1. sends message to extension to get delay (and potentially other) settings, value returns via
1. value returns via message, which calls
1. _process_qDelay_(), which then enters the main process of..
1. _runComparison3()_  (I think there were two previous functions that worked on older page 23andMe formats).

## Main loop - runComparison3()
1. scans the current list of (up to 10) matching ICW relatives and prepares a queue of two-way chromosome browser comparisons to run: each record in the queue includes the two names and their UIDs. The comparison between profile  and match is included only once, and it adds one entry for profile to ICW relative and another for Match to ICW-relative. 
1. The comparisons are run by default only for ICW with overlapping segments, but if shift was held down then all chromosome matches are compared and saved.
1. ICW matches are always ignored if they are not revealing their DNA segments.
1. It then calls _launch_next_IBD_query()_ requests all data in the queue, and once the queue is empty jumps to the next page.

## queue processing
1. _launch_next_IBD_query()_  gets the next entry off the queue and calls _run_query()_ with paired UIDs and names
1. run_query sends message to extension, with request to "checkIfInDatabase" and ID info, plus "skipDBQuery" set to False.(why?) It inlcudes `mode:"checkIfInDatabase"` as well as `checkIfInDatabase:true`. Since both places that make this call use the constant true, it seems redundant - the latter is never checked- removed after V1.0.0
