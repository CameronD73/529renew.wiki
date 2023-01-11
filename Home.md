**Disclaimer**: these notes are written by people interested in the use of the extension and whose understanding of javascript programming in this context ranges from "not much" to "even less".  Some of the statements made here may well be quite wrong. Learning via the deep end...

This page was created initially for communication of notes regarding development of the version 3 extension.


Edit this page as you see fit, preferably using [Markdown](https://help.github.com/articles/github-flavored-markdown/) syntax, not HTML. To add a new page, reference it within brackets, e.g.: [SamplePage] and then use parenthesis to name the new page.  You will see plenty of examples when you edit this page.

## Migration from _529 and You_ to _529Renew_
### Save your data
Export your data from the old database: choose All users, All chromosomes and  ___use Alt-click___ on the "save CSV" to get all the database contents. This will only export build 37 results.  There is no plan to process build 36.

If you cannot install the interim V2 manifest and export your file to CSV there is another solution. Follow those instructions as far as saving your database.  Then ask us for more details, either raise an issue here, or post to the GDAT facebook group.

### Import to 529Renew
The `Import CSV` button on the results tab page understands the format used by 529 and You (it has not changed) and so can import all saved data, with the exception of a few  fields that we suspect had very litte use.

## Original issues leading to the development here.
With the release of a working version for Manifest V3 in 2022, the remaining points are moot.
### installing Manifest V2
#### original version 3.3.0.0
An archive of the original extension page can still be seen at [Crx4Chrome.com](https://www.crx4chrome.com/extensions/nekcpognkifhchlmgddjajmaiplidfhn/)
and the crx extension file can be downloaded from there.
However, neither Chrome nor Edge permit installing of the crx file even in developer mode and after you click through the warnings.
#### interim modified code
There are [some notes on installing a test version of manifest V2](Installing-manifest-V2-code).

### Manifest version 2 problems
The V2 extension will stop working for everybody in early 2023, according to the Chromium development timetable.
It has already been removed for the Chrome Store (for unknown reasons) and does not work for some users.

Aside from those facts, the rapid access to web resources that takes place when scanning for triangulations causes the 23 and me servers to block access until the user logs in again and robotically passes two "I am not a Robot" captcha screens.
Some users have reported success with installing the suggested "Privacy Pass", but it does not work for everyone.

This code development started with modifications to add a delay between each request to reduce the load on the server.

### Migration issues
* Issues regarding the [changes around manifest V3](Migration-and-Database)

### development plan
* [Unused code](Unused-Code) that are proposed to be removed.
* [User settings](User-Settings)
* proposed [schema changes for V3](DB-Schema-changes)
