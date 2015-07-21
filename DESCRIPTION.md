## DESCRIPTION

__regd__ is a server daemon program for permanently or temporarily storing 
information in the form of name/value pairs (tokens) and returning it 
in response to commands.

__regd__ can run either as a _network server_ on a dedicated HOST:PORT address
or as a _local server_ using a file on the machine where it was started 
("Unix file socket") as the server address.

Once __regd__ server is started it remains running and responds to commands
which are sent to it. Commands manage the server behaviour and are used 
for adding information to the server storage, retrieving or deleting it, 
restarting and stopping the server, getting reports or server variable values, 
etc. When not executing a user command __regd__ server remains in idle state
and consumes almost no resources. 

Commands can be sent to the running __regd__ server in one of two ways: 
via command line using __regd__ as a client, or via sockets. Both these ways
can be used for connecting to __regd__ both manually and programmatically.

Any user on a system can have her own __regd__ server running, containing 
her own information. If needed, one user can have several __regd__ server 
instances running with different server names and different sets of information. 
Each server instance has its own persistent and temporary storage and its
own permission access level.

Each regd server running on a file socket can have one of three permission 
access levels for all its data: _private_, _public-read_ or _public_.