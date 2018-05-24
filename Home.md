* [The Stack](https://github.com/khanactl/mcorpus/wiki/the-stack)
The project's code dependencies.
* [The db schema](https://github.com/khanactl/mcorpus/wiki/db-schema)
The mcorpus rdbms database schema ddl and declaration of stored procedures.  The backend described.
* [The mcuser login process](https://github.com/khanactl/mcorpus/wiki/mcuser-login-process)
A data flow diagram identifying all the key logical steps in the server handing of an mcuser login request. Only logged in mcusers (determined by the presence of a valid JWT cookie) may access the data.
* [The mcuser logout process](https://github.com/khanactl/mcorpus/wiki/mcuser-logout_process)
A data flow diagram identifying all the key logical steps in the server handing of an mcuser logout request. 
* [The jwt status assessment process](https://github.com/khanactl/mcorpus/wiki/JWT-Status-Assessment-Process)
A data flow diagram enumarating the steps involved to determine the status for the mcorpus JWT cookie in a incoming http request.
