# Users
1. Unregistered/Unauthenticated User
2. Authenticated User


## Sign Up:
 * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
  >  When on the "/" landing page:
   ** I would like to find a button on the navigation that clearly shows a sign up button that opens a modal
   ** I would like to be able to enter my email, username, and preferred password with a confirm password field.
   ** I will be given the option to upload a profile image, and a bio which can be updated later on.
   ** I would like the website to sign me in successfully and direct me to the "/home" page.
 * When I enter invalid data on the sign-up form:
   ** I would like the form to inform me of validations that did not pass and notify me of the reasons these fields did not pass

## Log in:
 * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form displayed on the landing page
  * When I'm on the "/" landing page:
   ** I would like to enter my email and password on a clearly laid out form.
   ** I would like the website to log me in upon successful completion so that I can access the site's functionality
  * When I enter invalid data on the log-in form:
   ** I would like the website to inform me of the validations I failed to pass, and ntoify me of the reason these fields did not pass.

## Demo User:
 * As an unregistered and unauthorized user, I would like to find an easy to find "demo user" button on the "/" landing page to allow me to visit the site as a guest without signing up or logging in.
  ** When I'm on either the sign up form modal or landing page where the log in form is:
    * I can click on the Demo User button to log me in and allow access as a normal user.  So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out:
 * As a logged in user, I want to log out via a drop down menu in the navigation bar via an easy to find button for logging out.
  ** While on any page of the site:
  ** The navigation bar will have the option to display the user info along with the option to log out to keep my information secure and redirect back to the landing page. 


# 1. Albums

## View Albums
 * As a logged in user, I want to be able to view a user's albums on their profile
 * When I'm on the /:userid/albums page:
  * I can view all of the users albums

## Create Album
 * As a logged in user, I want to be able to create an Album.
  * When I'm on the /:userid/albums page:
   * I should be able to click on the "create album" button which will open a modal form
   * I can add a category, title, cover, and description and create the album.
   * This will add the album to the user's profile and to the home page for other users to view

## Updating Album
 * As a logged in user, I want to be able to edit an Album.
  * When I'm on the /:userid/albums page:
   * I should be able to click on the ( ... ) menu to give me the option of editing the album.

## Delete Album
 * As a logged in user, I want to be able to edit an Album.
  * When I'm on the /:userid/albums page:
   * I should be able to click on the ( ... ) menu to give me the option of deleting the album.
   * I will be prompted to confirm the delete


# 2. Posts

## View Posts
 * As a logged in user, I want to be able to view a user's posts under an album
 * When I'm on the /:userid/albums/:albumid page:
  * I can view all of the posts associated with that album
 * If I click on a single post, I can view that single post along with it's likes and comments in a modal as well as when it was posted

## Create Post
 * As a logged in user, I want to be able to create a Post.
  * When I'm on the /:userid/albums/:albumid page:
   * I should be able to click on the "create post" button which will open a modal form
   * I can add a headline, content, and image to create the post.
   * This will add the post to the album associated with that user

## Updating Post
 * As a logged in user, I want to be able to edit a Post.
  * When I'm on the /:userid/albums/:albumid page:
   * I should be able to click on the ( ... ) menu to give me the option of editing the post.

## Delete Post
 * As a logged in user, I want to be able to delete a Post.
  * When I'm on the /:userid/albums/:albumid page:
   * I should be able to click on the ( ... ) menu to give me the option of deleting the album.
   * I will be prompted to confirm the delete


# 3. Comments

## View Comments
 * As a logged in user, I want to be able to view a user's comments under a Post
 * When I'm on the /:userid/albums/:albumid/posts page:
  * If I click on a single post, it will open up a modal of that post where I can view all of the comments associated with that post

## Create Comment
 * As a logged in user, I want to be able to create a Comment.
  * When I'm on the /:userid/albums/:albumid/posts/:postid page:
   * I should be able to click on the "create comment" button which will open a form
   * I can add content to create the comment.
   * This will add the comment to the post associated with that user's album

## Updating Comment
 * As a logged in user, I want to be able to edit a Comment.
  * When I'm on the /:userid/albums/:albumid/posts/:postid page:
   * I should be able to click on the ( ... ) menu to give me the option of editing the comment.

## Delete Comment
 * As a logged in user, I want to be able to delete a Comment.
  * When I'm on the /:userid/albums/:albumid/posts/:postid page:
   * I should be able to click on the ( ... ) menu to give me the option of deleting the comment.
   * I will be prompted to confirm the delete

# 4. Likes

** Add Like
 * As a logged in user, I should be able to give a like to another user's posts
** Remove Like 
 * I should also be able to remove my like for that post as well


# 5. Follows

** Add Follow
 * As a logged in user, I should be able to follow another user's profile
** Remove Follow
 * I should also be able to unfollow another user's profile



