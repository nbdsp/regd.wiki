In _regd_ documentation the term _token_ designates the basic unit
of information storage. A token consists of a token identifier (_name_)
and data (_value_), which is associated with this name.  

_Token name_ is a Unicode string and can hold arbitrary Unicode values with
few exceptions mentioned further in NOTES section. The token name is used 
as the identifier of the token in operations with the token.

_Token value_ can be either a Unicode string with arbitrary Unicode values,
or a binary data consisting of raw byte values.

Tokens are grouped in _sections_. Sections have their own names and can 
contain other sections. Overall the tokens and sections organization structure 
resembles the hierarchical structure of files and directories, with naming
convention being similar to the Unix file and directory naming rules.

Each token is stored at a unique address which consists of the "section path"
and the token name:

`section1/section2/tokenName1`

To store a token in a certain section, the section name (and the names of all 
containing sections - "section path") must be specified along with the token name 
when the token is added to a server:

`regd add "section1/section2/tokenName1 = tokenValue1"

If the section path is not specified when a token is added, the token is stored
in the default section and can be accessed without a section name.

To access the token value, the fully qualified name token name (the section path
and the token name) must always be used:

`regd get "section1/section2/tokenName1"`

(Note the absence of '/' character in the beginning of the section path.)
The fully qualified name includes one more component: the token storage type.

A token can be one of two types regarding its lifetime:
_session_ token or _persistent_ token. Session tokens 
exist in the server storage from the moment of their addition
until the program's exit or until their removal.
Persistent tokens are automatically stored in a disk file, automatically 
loaded to the registry on each program start and exist until
they are explicitly removed with a removal command.

When a token is added to a server, it is added by default as a session token. 
To add a token as a persistent token, the __--pers__ option should additionally 
be specified:

`regd get "section1/section2/tokenName1" --pers`

So one can have two tokens on one server with identical section paths and names,
but with different storage types. When adding or accessing session tokens, only their
section path and name must be specified. When adding or accessing persistent tokens,
the __--pers__ flag must be added to the query options.