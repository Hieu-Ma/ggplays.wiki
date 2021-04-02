# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the `/signup` page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent reviews.
          * So that I can easily log out to keep my information secure.

# Games
## Viewing Games
* As a logged in or logged out user, I want to be able to see a list of games
   * When on the `/`:
      * I can view categories of games and I can click on a specific game
         * So that I can view information about the game and be able to create/edit/delete my review on that game

# Play Status Shelf
## Updating Play Status Shelf


## Creating Play Status Shelf
* As a logged in user, I want to be able to create my own Play Status Shelf
   * When I'm on the `/games/:id`

# Reviews

## Creating Reviews
* As a logged in user, I want to be able to post new reviews.
   * When I'm on the `/games/:id`:
      * I can write and submit a new review.
         * So that I can share my thoughts about online games with friends.

## Viewing Reviews
* As a logged in user or logged out user, I want to be able to view a selection of reviews of a game.
   * When I'm on the `/games/reviews` page:
      * I can view the reviews based off of the game's popularity.
         * So that I can read and interact with the thoughts of my friends.

* As a logged in user or logged out user, I want to be able to view a specific review and its associated comments and votes.
   * When I'm on the `/games/reviews/:id` page:
      * I can view the reviews based off of the game's popularity.
         * So that I can read and interact with the thoughts of my friends.

## Updating Reviews
* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review anywhere that it appears.
  * When I'm on the `/games/reviews`, `/games/reviews/:id`, or `/users/:id/reviews`
     * I can edit the rating and the content of the review.  
        * So that I can make any changes to my review.

## Deleting Reviews
* As a logged in user, I want to be able to delete my review/rating by clicking a delete button associated with the review anywhere that it appears.
  * When I'm on the `/games/reviews`, `/games/reviews/:id`, or `/users/:id/reviews`
     * I can click "Delete" to permanently delete a review/rating I have posted.
        * So that when I realize I shouldn't have publicly said something, I can easily remove it.