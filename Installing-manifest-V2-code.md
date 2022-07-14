It is no longer possible to supply a manifest V2 extension to the Chrome store.

This is the only way I am aware of - installing an extension in developer mode.  In doing so you are installing code directly from here, with no vetting by the Chrome Store.

## modifications
The code was unpacked from the 529andYou extension, version 3.3.0, and then modified somewhat.
* The image/icon files did not have a licence permitting reuse, so I created another set, obviously different but not too dissimilar
* rewrote code to get triangulation segments to introduce a delay between each request
* base-pair addresses are no longer rounded (you can edit the code to return to previous behaviour of rounding to 1 million)
* save to CSV always includes the 23 and me ID code (using shift when you click now makes no difference)

## Installation
These notes were developed under Windows-10

### create a new profile
This is_ highly recommended_ - it will isolate the extension completely from all other extensions and your personal data in your normal profile.
It will also reduce the chance of any conflicts between this version of the code and the original 529andYou code.
* click on profile icon and _add profile_
* avoid any steps of creating new accounts (Google or Microsoft)
* choose a colour scheme to make it clear it is not your normal profile.
* 