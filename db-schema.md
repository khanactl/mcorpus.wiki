The essential aspects of the mcorpus database design.

## mcuser sub-schema
The tables and db objects enabling user authentication for access to the mcorpus api.

![mcuser sub-schema](https://github.com/khanactl/mcorpus/blob/master/mcorpus-doc/mcuser-sub-schema.png)

### mcuser table
Each mcuser record represents a pre-defined user that is allowed to access the mcorpus api.
An mcuser is able to login and logout.  Only logged-in mcusers are able to interact with the api.

### mcuser_audit table
An mcuser_audit record is created when an mcuser does one of the following:
* Login
* Logout
* Issues a GraphQL query (TODO)

## member sub-schema
This part of the mcorpus db schema holds the actual corpus of member data that is accessed through the GraphQL api.