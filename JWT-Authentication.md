An encrypted and signed JWT in the form of a **secure**, **http-only** cookie is used to authenticate all incoming GraphQL requests (/graphql).  Http clients are issued a JWT upon successful login by username and password.  /loginPage is the html form page from which POST login requests are made to /login.  Clients must login by username and password when no JWT cookie is present or when an existing one has expired.

A database stored procedure is used to verify username and password logins.  Refer to the [[mcorpus database schema|db-schema]] for database schema details.

JWT authentication is stateless at the application level meaning no in-memory sessions are required.  However, this comes at the price of having to issue a distinct jdbc call to the backend to verify the inbound JWT is valid for every incoming /graphql request.  As a mitigation from having to hit the backend database for every request, we cache JWT IDs with their associated status in-memory for a short, configurable amount of time say 5 minutes.

The backend db stores every JWT issued along with its expiration date, blacklist status and the status of the associated user (mcuser).  This enables a JWT to be invalidated at any time regardless of its expiration claim by either updating its blacklist status or invaliding the associated mcuser's status.  Invalidating an mcuser's status invalidates every active JWT issued to that user whereas setting a particular JWT's blacklist status only applies to that JWT.  Multiple JWTs may be issued to a single mcuser.

***

The JWT claims used by the mcorpus GraphQL API are:
* **issuer** - The host name of the GraphQL server (e.g.: https://www.mcorpus-aws.net)
* **audience** - The 'client origin' token: "{remote-address-host}|{X-Forwarded-For}" of the sourcing http request that successfully logged in a known JWT user by username and password.  *The client origin of all http graphql requests are verified against the audience claim of the received JWT cookie in the same request.*
* **JwtId** - Randomly generated UUID
* **subject** - The mcuser id (This claim binds the JWT to an mcuser held in the backend)
* **issueTime** - The instant when the JWT was created
* **expirationTime** - The JWT expiration date-time
* **roles** - The business-wise roles the bound mcuser has at the time of JWT creation.  We cache the roles in the JWT to avoid costly db lookups for every request.  These roles are used at the GraphQL layer to assess whether or not a JWT can see certain types and fields.