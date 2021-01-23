The Juice Box's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## `GET /api/session`

Returns the user object found on the request that matched the token on the request, if any.

## `POST /api/session`

Returns the user object that has matching credentials to the credentials sent to the server, if any.

## `DELETE /api/session`

Returns a message of `'success'` upon clearing the authentication token.

## `POST /api/users`

Returns the user object if the credentials sent met the requirements and the server was able to create the new account.
