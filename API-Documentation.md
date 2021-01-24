The Juice Box's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## Session Routes

### `GET /api/session`

Returns the user object found on the request that matched the token on the request, if any.

### `POST /api/session`

Returns the user object that has matching credentials to the credentials sent to the server, if any.

### `DELETE /api/session`

Returns a message of `'success'` upon clearing the authentication token.

### `POST /api/users`

Returns the user object if the credentials sent met the requirements and the server was able to create the new account.

### `POST /api/session/demo`

Returns the demo user object

## User Profile Routes

### `GET /api/users/:userId`

Returns the safe user object for the specified user

## Drinks Routes

### `GET /api/drinks`

Returns all the drinks

### `POST /api/drinks`

Returns the new drink object

### `GET /api/drinks/:drinkId`

Returns the drink object matching the specified id with its related reviews

### `PUT /api/drinks/:drinkId`

Returns the updated drink object matching the specified id

### `DELETE /api/drinks/:drinkId`

Returns a message of `'success'` upon successful deletion of the drink object and its related reviews

## Drink Review Routes

### `POST /api/drinks/:drinkId/reviews`

Returns the new review object if it passes validation

### `PUT /api/drinks/:drinkId/reviews/:reviewId`

Returns the updated review object if it passes validation

### `DELETE /api/drinks/:drinkId/reviews/:reviewId`

Returns a message of `'success'` if the review was deleted successfully

## Bonus: Venue and Venue Review Routes

### `GET /api/venues`

Returns all the venues in an array of venue objects

### `GET /api/venues/:venueId`

Returns the venue object matching the specified id along with related reviews, else a message of `'Venue not found'`

### `PATCH /api/venues/:venueId`

Returns the Check In object with the current timestamp

### `POST /api/venues/:venueId/reviews`

Returns the new review object

### `POST /api/venues/:venueId/reviews/:reviewId`

Returns the updated review object

### `DELETE /api/venues/:venueId/reviews/:reviewId`

Returns a message of `'success'` upon successful deletion of the review
