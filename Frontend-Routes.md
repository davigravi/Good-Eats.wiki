# User-facing routes
## `/login`
### Log in page
This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays a sign up form
* `GET /signup`
* `POST /signup`

## `/`
### Home Page
This page displays the ten most recent Restaurant updates, as well as a navigation bar with login/signup or logout buttons. Each Restaurant has a like and dislike button if the user is logged in. Logged in users can update their restaurants' status on this page.

* `POST /restaurantlists/`
* `DELETE /restaurantlists/:id`

## `/myrestaurants/`
### My Restaurants
This page displays any restaurants in my visited/want-to-visit/reserved lists, as well as a navigation bar with all of my lists. I can look at all the restaurants in a specific list by clicking on the list.

* `GET /myrestaurants/`
* `POST /myrestaurants/lists`
