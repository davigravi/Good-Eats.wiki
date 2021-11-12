# GoodEats

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form, 
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), 
    * So that I can try again without needing to refill forms I entered valid data into.

## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of that I failed to log in and repopulate the username
      * So that I can attempt to sign in again.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the Home page displaying popular restaurants
      * So that I can easily log out to keep my information secure.

# GoodEats

## Create GoodEats
* As a logged-in user, I want to be able to add a restaurant to My Restaurants.
  * When I'm on the `/restaurant-feed`, `/restaurants/:id` page
    * I can mark a restaurant as want-to-visit/reserved/visited and/or liked/disliked.
    * I can add a restaurant to one of my saved lists
      * So that I can keep track of restaurants I'm interested in and share those with my friends.

* As a logged-in user, I want to be able to create a new list in MyRestaurants
  * When I'm on the `/my-restaurants` page
    * I can create a new list of restaurants
      * So that I can add new restaurants to this list and keep MyRestaurants organized.

* As a logged-in user, I want to be able to write a review of a restaurant I've visited
  * When I'm on the `/restaurants/:id` page of a restaurant with a status of visited
    * I can access and submit a form for a new review for that restaurant
      * So that I can share my thoughts on the restaurant and influence its rating.

## View GoodEats
* As a logged-out user, I want to be able to see the hottest restaurants.
  * When I'm on the `/` page
    * I can see a list of the hottest restaurants
      * So that I can see good places to eat.

* As a logged-in or logged-out user, I want to be able to view details of a specific restaurant.
  * When I'm on the `/restaurants/:id` page
    * I can see information about the restaurant, the restaurant's status (if logged-in), the restaurant's rating, and the restaurant's reviews
      * So that I can determine if I would like to visit that restaurant.

* As a logged-in user, I want to be able to see restaurants my friends have interacted with.
  * When I successfully log in
    * I'm redirected to the `/restaurant-feed` page and see a feed with my friends' recent restaurant activity
      * So that I can see and interact with restaurants that my friends have interacted with.

* As a logged-in user, I want to be able to see the lists of restaurants I've interacted with.
  * When I'm on the `/my-restaurants` page
    * I can see a full list of restaurants organized by status (visited, want-to-visit, reserved, liked, disliked) or category
      * So that I can make plans to visit restaurants in want-to-visit
      * So that I can make updates to restaurant statuses or categories as necessary

## Update GoodEats
* As a logged-in user, I want to be able to update the status of a restaurant I've interacted with.
  * When I'm on the `/restaurants/:id` page or encounter that restaurant in my feed or MyRestaurants
    * I can update the status between want-to-visit/reserved/visited and/or liked/disliked
      * So that I can accurately reflect which restaurants I've visited and keep track of them.

* As a logged-in user, I want to be able to update restaurant reviews that I've written.
  * When I'm on the `/reviews/:id` page of a review I've written
    * I can update the rating and/or review of the restaurant
      * So that I can revise any mistakes I made and/or update the review to reflect my current opinion of the restaurant.

## Delete GoodEats
* As a logged-in user, I want to be able to delete the status of a restaurant I've interacted with.
  * When I'm on the `/restaurants/:id` page or encounter that restaurant in my feed or MyRestaurants
    * I can delete the status and/or remove the restaurant from any lists it belongs to
      * So that if I'm no longer interested in that restaurant, I won't see it in MyRestaurants.

* As a logged-in user, I want to be able to delete restaurant reviews that I've written.
  * When I'm on the `/reviews/:id` page of a review I've written
    * I can delete the review of the restaurant
      * So that when I no longer want my review to be seen, I can easily remove it.