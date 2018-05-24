mcorpus authentication for GraphQL api requests is based on the validity of a JWT cookie.  mcorpus issues a JWT cookie upon successful mcuser login where a username and password is submitted.  Upon successful verification of the username and password, an **encrypted** and **signed** JWT is generated and sent back to the http client as a **secure**, **http-only** cookie.  mcorpus uses the [nimbus-jose-jwt](https://connect2id.com/products/nimbus-jose-jwt) library directly for JWT processing.  For every mcorpus GraphQL api request, the JWT cookie status is determined before any data is able to be fetched or mutated.

The JWT status is one of the following:
 * **NOT_PRESENT_IN_REQUEST** - No JWT present in the received request.
 * **BAD_TOKEN** - JWT is present but is not parsable.
 * **BAD_SIGNATURE** - JWT signature check failed.
 * **BAD_CLAIMS** - The JWT claims are not parsable.
 * **BAD_ISSUER** - The JWT issuer claim is bad.
 * **BAD_AUDIENCE** - The JWT audience claim is bad.
 * **BAD_SUBJECT** - The JWT subject claim is bad.
 * **BAD_JWTID** - The JWT ID claim is bad.
 * **NOT_PRESENT_BACKEND** - The JWT ID was not found in the backend database.
 * **EXPIRED** - JWT has valid signature but has expired.
 * **BLOCKED** - Either the jwt id or mcuser id are logically blocked by way of backend check.
 * **ERROR** - An error occurred checking for JWT validity on the backend.
 * **VALID** - JWT is valid.  You may proceed forward.

Below is the complete data flow of this process baked into the server code that determines the status of an incoming JWT cookie:

![mcorpus JWT Status Assessment Process Data Flow Diagram](https://github.com/khanactl/mcorpus/blob/master/mcorpus-doc/mcorpus-determine-jwt-status-data-flow.png)