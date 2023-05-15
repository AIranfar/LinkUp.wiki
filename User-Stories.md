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

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

# Posts

## Create Post

* As a logged in user, I want to be able to be able to add new posts.
    * Post creation will require:
        * Post Content
        * Image (if applicable)
        * Post time and date

## Get Post

* As a logged in user, I want to be able to get all posts that I have created
    * Each users profile should show:
        * list of all posts newest first
        * number of likes of each post
        * Time and date of each post

## Update Post

* As a logged in user, I want to be able to edit my posts
    * I would click on the edit post button
        * I can edit the content of the post
        
## Delete Post

* As a logged in user, I want to be able to remove any unwanted posts
    * I would click on the delete post button
        * A confirm delete modal would open up

# Comments

## Create Comment

* As a logged in user, I want to be able to be able to add new comments on other peoples posts or my own
    * Comment creation will require:
        * Comment Content
        * Comment time and date

## Get Comment

* As a logged in user, I want to be able to get all comments on a specific post
    * Each post should show:
        * list of all comments newest first
        * Time and date of each comment

## Update Comment

* As a logged in user, I want to be able to edit my comments that I have left on posts
    * I would click on the edit comment button
        * I can edit the content of the comment
        
## Delete Comment

* As a logged in user, I want to be able to remove any unwanted comments
    * I would click on the delete comment button
        * A confirm delete modal would open up
