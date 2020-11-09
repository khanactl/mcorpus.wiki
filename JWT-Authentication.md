Clients are authenticated and managed using signed and encrypted JWTs (JWE) conforming to the short-lived JWT and long-lived refresh token scheme ([RFC 6749](https://tools.ietf.org/html/rfc6749#section-1.4)).

Clients login by username and password through the jwtLogin graphql mutation method.  When such login requests are successful, a signed and encrypted (opaque) JWT and its expiration date are returned in the graphql method response.  If unsuccessful, an error message is returned instead.

The mcorpus backend tracks issued JWTs in a stateful manner at the database level.  JWTs statuses are cached in-memory at the application level for a configurable amount of time defaulting to 5 minutes.  By caching JWT statues we avoid having to issue costly jdbc calls to the backend for every incoming graphql request.

JWTs are strongly bound the client that generated the JWT by setting the JWT audience claim value to the "client origin" - the client's resolved IP address.  Client IP address are resolved in mcorpus graphql api according to this scheme:
1. If the X-Forwarded-For http header is present use the first IP address in this http header value. 
2. Otherwise, use the remote socket address gotten from the Netty API.
3. If either of the above do not resolve to a valid IP address request processing halts and an http client error is immediately returned.

After successful jwt login any subsequent http request whose resolved client origin does not match the embedded JWT audience claim of the provided JWT in that request, an http client error response is returned.

The backend db stores every JWT issued along with its expiration date, blacklist status and the status of the associated user (mcuser).  This enables a JWT to be invalidated at any time regardless of its expiration claim by either updating its blacklist status or invaliding the associated mcuser's status.  Invalidating an mcuser's status invalidates every active JWT issued to that user whereas setting a particular JWT's blacklist status only applies to that JWT.  Multiple JWTs may be issued to a single mcuser.

***

The JWT claims used by the mcorpus GraphQL API are:
* **issuer** - The host name of the GraphQL server (e.g.: https://www.mcorpus-aws.net)
* **audience** - The client origin (the resolved IP address of the sourcing http request requestng JWT login)
* **JwtId** - Randomly generated UUID
* **subject** - The mcuser id (This claim binds the JWT to an mcuser held in the backend)
* **issueTime** - The instant when the JWT was created
* **expirationTime** - The JWT expiration date-time
* **roles** - The business-wise roles the bound mcuser has at the time of JWT creation.  We cache the roles in the JWT to avoid costly db lookups for every request.  These roles are used at the GraphQL layer to assess whether or not a JWT can see certain types and fields.