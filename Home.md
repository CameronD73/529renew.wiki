**Disclaimer**: these notes are written by people interested in the application of the extension and whose understanding of javascript programming in this context ranges from "not much" to "even less".  Some of the statements made here may well be quite wrong.

This page was created initially for communication of notes regarding development of the version 3 extension.


Edit this page as you see fit, preferably using [Markdown](https://help.github.com/articles/github-flavored-markdown/) syntax, not HTML. To add a new page, reference it within brackets, e.g.: [SamplePage] and then use parenthesis to name the new page.  You will see plenty of examples when you edit this page.

## installing interim Manifest V2
There are [some notes on installing a test version of manifest V2](Installing-manifest-V2-code)

## Manifest version 2 problems
The V2 extension will stop working for everybody in early 2023, according to the Chromium development timetable.
It has already been removed for the Chrome Store (for unknown reasons) and does not work for some users.

Aside from those facts, the rapid access to web resources that takes place when scanning for triangulations causes the 23 and me servers to block access until the user logs in again and robotically passes two "I am not a Robot" captcha screens.
Some users have reported success with installing the suggested "Privacy Pass", but it does not work for everyone.

This code development started with modifications to add a delay between each request to reduce the load on the server.

## Migration issues
* Issues regarding the [changes around manifest V3](Migration-and-Database)

## development plan
* [Unused code](Unused-Code) that are proposed to be removed.
* [User settings](User-Settings)
* proposed [schema changes for V3](DB-Schema-changes)
