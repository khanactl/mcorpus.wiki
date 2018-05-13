The essential aspects of the mcorpus database design.

## mcuser sub-schema
The tables and db objects enabling user authentication for access to the mcorpus api.

![mcuser sub-schema](https://github.com/khanactl/mcorpus/blob/master/mcorpus-doc/mcuser-sub-schema.png)

### mcuser table
Each mcuser record represents a pre-defined user that is allowed to access the mcorpus api.
An mcuser is able to login and logout.  Only logged-in mcusers are able to interact with the api.
