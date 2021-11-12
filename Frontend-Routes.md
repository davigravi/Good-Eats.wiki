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

* `POST /api/restaurantlists/`
* `DELETE /api/restaurantlists/:id`

## `/myrestaurants`
### My Restaurants
This page displays any restaurants in my visited/want-to-visit/reserved lists, as well as a navigation bar with all of my lists. I can look at all the restaurants in a specific list by clicking on the list. I can access the review form for any restaurant in `/myrestaurants`. Logged in users can update their restaurants' status on this page.

* `GET /myrestaurants`
* `POST /lists`
* `POST /api/restaurantlists`
* `DELETE /api/restaurantlists/:id`

## `/restaurants/:id`
### Restaurant Information
This page displays information for a specific restaurant. I can access the review form for this restaurant and /or update the status on this page.

* `GET /restaurants/:id`
* `POST /api/restaurantlists/`
* `DELETE /api/restaurantlists/:id`

## `/restaurants/:id/reviews/new`
### New Review Form
This page displays a review form to write a new review for a specific restaurant. I can give the restaurant a rating and submit a review for this restaurant on this page.

* `GET /restaurants/:id/reviews/new`
* `POST /reviews`

## `/reviews/:id/edit`
### Edit Review Form
This page displays a review form to edit a review the user has previously submitted. I can update the restaurant's rating and/or revise the content of the review. I can also delete the review from this page.

* `GET /reviews/:id/edit`
* `POST /reviews/:id/edit`
* `POST /reviews/:id/delete`