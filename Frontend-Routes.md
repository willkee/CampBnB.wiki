# Frontend Routes

## Splash Page

Users will land on this splash page upon first visiting the site. There will be a brief description of the site's purpose, and buttons to sign up, log in, or just continue on to browse.

- `GET /`

## Home (Main) Page

This page will display a list of currently available spots in a grid-like fashion.

- `GET /main`

## New Spot Page

This is a separate frontend route due to the amount of data needed to be entered by the user. Users will enter in all the details of the spot they want to host here.

- `GET /spots/new`