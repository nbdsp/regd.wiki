_regd_ server can use as its address either a local machine's file ("UNIX domain socket") 
or an Internet socket with an assigned IP address and port number. Any user on
a system can have multiple _regd_ servers of both types simultaneously 
running each with its own data storage. The main differences between file socket
servers and Internet socket servers are the following:

- File socket server runs using a usual filesystem file as its address and can 
only be accessed by users who have access to the filesystem where the file socket is
located. Whereas Internet socket servers can be accessed from any computer, from
which the network address of the _regd_ server can be reached.

- File socket servers have access permission system which allows to restrict access
to data only to certain users accounts, and can be used for safely sharing private 
data only between trusted users. Internet socket servers can only restrict data 
access to certain IP addresses from which they accept commands.