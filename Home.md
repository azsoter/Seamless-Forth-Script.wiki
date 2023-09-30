# The Seamless Forth Scripting Engine

The Seamless Forth Scripting Engine is a forth system that is meant to be embedded inside
some larger C program. It is aimed at making the integration as easy as possible by
providing the ability to call Forth from C and C from Forth with relatively little glue code.
It is not really a standard Forth systems as a number of words,
deemed to be not very useful for scripting, were left out.
The ones actually implemented are trying to conform to Forth language standards, and as such
are not documented in this Wiki as there are much better documents freely available that explain
what each standard Forth word means.

Of course for scripting some non-standard words may also prove to be useful.
For now there are only a few of them, but the list may grow later.
Here is a list of non-standard words and their use.

## List of non-standard Forth words provided by the system.

["](quote)

[.wordlists](dot‐WORDLISTS)

[help](HELP)

[vocabulary](VOCABULARY)

