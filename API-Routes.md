## Users

Users can sign up for a new account through the sign up button on the splash page or the navigation bar.

- `POST /api/users`

Users can log in to an existing account through the log in button on the splash page or the navigation bar.

- `POST /api/session`

Users can change their first and last name through the profile page - profile settings tab.

- `PUT /api/users/:id`

Users (except for the demo user) can change their email address.

- `PUT /api/users/:id/email`

A logged in user can log out at any time.

- `DELETE /api/session`

<br>

## Spots

A list of currently available spots will be displayed on the main page (minimal information).

- `GET /api/spots`

Full details of a specific spot on the single spot page.

- `GET /api/spots/:id`

An authenticated user may add a new spot to the list of spots.

- `POST /api/spots`

An authenticated owner of a spot may update the details of their spot.

- `PUT /api/spots/:id`

An authenticated owner of a spot may switch it from open to closed. (accepting/not accepting new bookings).

- `PATCH /api/spots/:id/switch`

An authenticated owner of a spot may delete their spot.

- `DELETE /api/spots/:id`

<br>

## Bookings

An authenticated user may get a list of their bookings, both past and upcoming.

- `GET /api/bookings`

An authenticated user may make a new booking at an "open" spot.

- `POST /api/spots/:id/book`

An authenticated owner of a booking may change the number of people up to the maximum capacity of the spot (if the booking is in the future.)

- `PATCH /api/bookings/:id`

An authenticated owner of a booking may delete (cancel) a booking if it is in the future.

- `DELETE /api/bookings/:id`