The mcorpus database is comprised of these tables:
* **mcuser** - Table of users allowed to access the member corpus.
* **mcuser_audit** - Logs when an mcuser logs in or out along with the http request origin and request timestamp.
* **member** - The primary member table comprised of the member primary key UUID, name and member status.
* **mauth** - Related one table to the member table holding member PII (Personally Identifiable Information) related fields.  Namely: dob, ssn, email, phone, username and password.
* **member_audit** - Logs when a member logs in or out along with the http request origin and request timestamp.

The database can be divided into two 'sub-schemas':
* mcuser sub-schema
* member sub-schema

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
This part of the mcorpus db schema holds the actual corpus of member data that is accessed through the GraphQL api once an mcuser has logged in.

![member sub-schema](https://github.com/khanactl/mcorpus/blob/master/mcorpus-doc/member-sub-schema.png)