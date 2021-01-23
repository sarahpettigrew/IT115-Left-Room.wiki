# BCHS Stack

The BCHS Stack consists of OpenBSD, C, http(8), and SQLite. This stack is designed to offer maximum security, performance, and configuration. 

OpenBSD is a UNIX-like operating system designed with a primary focus of information security. The OS contains strong cyptography and randomization, limitations on memory access, and changes to system function calls that limit vulnerabilities.

C is a powerful semi-low level language that allows for high performance applications to be built. The low level of the language helps ensure that there are minimal abstraction layers that could potentially have vulnerabilities.

Http(8) is the built-in HTTP daemon (server) that is part of OpenBSD. Again this is done for security, OpenBSD contains many built-in servers and applications that are designed along side the operating system.

SQLite is used for performance and compatibility. It requires no configuration and covers 90% of what applications need from a database. This could be swapped out for PostgreSQL or MariaDB if more advanced functionality is needed.

While the BCHS stack may require more programming and security knowledge than other stacks it's security prowess is unmatched.