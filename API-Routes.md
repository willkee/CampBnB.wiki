## Users

Users can sign up for a new account through the sign up button on the splash page or the navigation bar.

- `POST /api/users`

Users can log in to an existing account through the log in button on the splash page or the navigation bar.

- `POST /api/session`

A logged in user can log out at any time.

- `DELETE /api/session`

## Spots

A list of currently available spots will be displayed on the main page.

- `GET /api/spots`

An authenticated user may add a new spot to the list of spots.

- `POST /api/spots`

An authenticated owner of a spot may update the details of their spot.

- `PUT /api/spots/:id`

An authenticated owner of a spot may delete their spot.

- `DELETE /api/spots/:id`

## Bookings

An authenticated user may get a list of their bookings, both past and upcoming.

- `GET /api/bookings`

An authenticated user may make a new booking at an "open" spot.

- `POST /api/spots/:id/book`

An authenticated user may delete (cancel) a booking if it is in the future.

- `DELETE /api/bookings/:id`