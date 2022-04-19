# Frontend Routes

## Splash Page

Users will land on this splash page upon first visiting the site. There will be a brief description of the site's purpose, and buttons to sign up, log in, or just continue on to browse.

- `GET /`

<br>

## Home (Main) Page

This page will display a list of currently available spots in a grid-like fashion.

- `GET /main`

<br>

## New Spot Page

This is a separate frontend route due to the amount of data needed to be entered by the user. Users will enter in all the details of the spot they want to host here.

- `GET /spots/new`

<br>

## Single Spot Page

This is a separate frontend route due to show all the details of a single spot. The owner of a spot can edit and delete the spot from here. This page will display an embedded Google Maps frame showing a graphical illustration of the location of the campsite.

- `GET /spots/:id`

<br>

## Profile

This is a separate frontend route for the user where the user can dynamically navigate between tabs displaying the current user's bookings, spots that the user owns, and for the user to change their first name, last name, or email address.

- `GET /profile`

<br>