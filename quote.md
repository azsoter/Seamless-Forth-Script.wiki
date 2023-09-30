__"__

Syntax: `" some text"` Stack effect ( -- c-addr length )

Parse the input until another double quote is found and push the address and length of the string delimited by it to the data stack.

It is basically the interpretation semantics of the standard word `S"`.
