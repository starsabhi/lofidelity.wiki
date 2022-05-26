# LofiCamp User Stories

# 1) Required: Authentication & Setup

### Replace default README File

-   As a Project Manager, I want to see a completed Readme file...
    -   so that I can understand more about your project.
-   Acceptance Criteria:
    -   [ ] Readme located at the root of your project has been updated with info from the wiki.

### Replace default favicon File

-   As a Project Manager, I want to see an updated favicon...
    -   so that I can easily identify your application in a list of tabs.
-   Acceptance Criteria:
    -   [ ] Favicon has been updated from the default icon provided by the project starter.
    -   https://favicon.io/emoji-favicons/national-park/

### Added: Navigation Bar 

-   As a User, I want to see a navigation bar at the top of the page
    -   so that I can easily navigate around the website.

-   Acceptance Criteria:
    -   [ ] At the top right of the page (inside the nav bar), there should be a div containing a search bar and link to the home page:
        -   [ ] As an unregistered and unauthorized user: a Log In button, a signup button and a demo button.
        -   [ ] As a registered and authorized user: The username displayed, and a Log Out button.
        -   [ ] When on the search page, the search bar moves to the body of the page.


### Deploy for the first time

-   As a Developer, I want to deploy my starter app to Heroku...
    -   so that I can make sure I can deploy changes consistently.
-   Acceptance Criteria:
    -   [ ] The cloned starter app has been deployed to Heroku.

### Create Link for About Page on the Home Page

-   As a Developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   Acceptance Criteria:
    -   [ ] There's a link to an about page containing all creators LinkedIn and GitHub profiles on the homepage of the application.

### Sign Up Functionality

-   As a User, I want to create an account...
    -   So I can seamlessly access the site's functionality.
    -   Added: So that I can create collections of hikes, write reviews/comments on hikes. 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a sign up form.
        -   [ ] Added: The form contains clear labeled fields: username, email, password, and confirm password
        -   [ ] Added: The form has a "Sign Up" button"
        -   [ ] Added: There is also a "Cancel" button that redirects the user to the homepage when clicked
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] The user is redirected to the home page after a successful account creation.
    -   [ ] The username will display if the logged in user in the upper right hand corner of the navbar.
    -   [ ] Added: If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] Added:  If I try to register with an email address or username that is already in use, it notifies me that the email address or username is already in use, and re-renders the form excluding password and confirmed password.


### Login Functionality

-   As a [pre-register] User, I want to login with my previously created account ..
    -   So that I can seamlessly access the site's functionality.
    -   Added: So that I can create collections of hikes, write reviews/comments on hikes. 
-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log In (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a login form [on a new page].
        -   [ ] Added: The form contains clearly labeled fields: email address, password
        -   [ ] Added: The form contains clear labeled fields: email address, password
        -   [ ] Added: The form has a "Log In" button
        -   [ ] Added: The form has a "Cancel" button that sends the user to the home page without logging in.
        -   [ ] Added: The form has a "Don't have an account? Sign Up" link.
    -   [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
    -   [ ] The user is redirected to the homepage after logging in.
    -   [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar.
        -   [ ] Added: The signup and log-in buttons will no longer be visible and a logout button appears
    -   [ ] Added: If the form was submitted with invalid data, the form should re-render with error messages and pre-populated email.
    

### LogIn/Signup Error handling Complete

-   As a Developer, I want to validate the LogIn/Signup forms being submitted...
    -   so my users have a good experience when using my application.
-   Acceptance Criteria:
    -   [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
    -   [ ] (Log In) A message is displayed that the login failed for the provided email address and password.
    -   [ ] (Sign Up) If the username/email already exists, the signup form fails.
    -   [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

### Logout Functionality Complete

-   As a Logged in User, I can log out of my account...
    -   so I can ensure it isn’t used without my permission.
    -   Added: so I can keep my information secure after i am finished using the website 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Log Out (only when logged in)
        -   [ ] Added: The navbar is correctly displayed on all page views of the website 
    -   [ ] When clicking this button/link the session ends and the user is logged out.
        -   [ ] Added:  An alert should pop up, notifying me that the website is logging me out.
        -   [ ] Added:  After logging out, the user should be redirected to the home page.
        -   [ ] Added:  After being redirected, the navbar should now show a Log In/Sign Up button, and no logout button or username should remain in the navbar.
    -   [ ] After logging out, when traveling to other pages in the app the user does not appear to be logged in.
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a Project Manager [or New User], I can use a Demo Account...
    -   so that I can use the application without having to use the signup form [or logging in].

-   Acceptance Criteria:
    -   [ ] A link/button appears in the nav bar titled “Demo Login” (only when logged out).
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.
    -   [ ] Added: When logged in as a Demo user, the signup and login buttons should be replaced with the username and a logout button
    -   [ ] Added: As a demo user, I should have access to the same functionality and views as any other user logged into the site
        -   [ ] Added: Specifically, I should have access to seeded demo collections and be able to edit seeded demo reviews

### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application doesn’t appear too similarly to the default application provided.
    -   NOTE: Specific style choices are up to you. But use common sense given your time, ability and wireframes.
-   Acceptance Criteria:
    -   [ ] Sign up and Login forms have been styled appropriately.



# 2) Songs

## Add Songs

# 3) Reviews

## Read Reviews

-   As a user (logged in or logged out) on a hike page I can see all of the reviews (both verbal content and a rating) for a specific hike...

    -   so I can make informed decision whether I want to take a specific hike

-   Acceptance Criteria:
    -   On a specific hike's profile page, under the hike's main descriptive information:
        -   [ ] There is a visual and numerical representation of the average rating for the hike
        -   [ ] Under that, there is a list of reviews, if any exist
        -   [ ] Each review consists of an individual user's rating (1-5) and optional comment text and the date hiked.
        -   [ ] The reviews are listed in order from most recently created.
        -   [ ] The list of reviews, if any, should be easy to read and tell apart from one another, listing a maximum of ten reviews per page.

## Create Reviews

-   As a logged in user I can evaluate a chosen hike using rating and I can leave a review for this hike...
    -   so that I can contribute to the site and share my hike knowledge with other users
-   As a logged in user I can rate the hike with only numerical rating without leaving a text review...

    -   because sometimes I'm exhausted after a good hike so I can't type a lot

-   Acceptance Criteria:
    -   [ ] On a specific hike page, there should be a button located before all Reviews that says 'Write a Review'
    -   [ ] When I click this button, a form pops up for creating a new review.
    -   [ ] In the form:
        -   [ ] There should be a star selector to assign the users rating for that trail. The user must select a rating of 1-5.
        -   [ ] There should be a textarea field for optional comment to append to the review.
        -   [ ] There should be a "Cancel" button to close out the Write Review form.
        -   [ ] The user should be able to click outside of the form to close the form, without submitting any inputted data.
        -   [ ] The form should clearly indicate what information is necessary.
        -   [ ] If the form is submitted with invalid data, the form should be rendered again with any error messages displayed and fields pre-populated with any data that was submitted.
        -   [ ] If the form is submitted with valid data, the form disappears, and the hike page now shows the user's rating/review added, without refreshing the page.

## Update Reviews

-   As a logged in user, I can edit my reviews I made...

    -   so that I can make changes to my reviews as desired

-   Acceptance Criteria:
    -   [ ] There should be a button under all reviews I created to edit that review
    -   [ ] Reviews created by different users do not show an edit button.
    -   [ ] When clicked, the edit button should reveal a pop-up form pre-populated with review info with a "Cancel" and "Submit" button
    -   [ ] The user should be able to click outside of the form to close the form, without submitting any inputted data.
    -   [ ] Upon submission, if invalid data is submitted, errors should be displayed for user.
    -   [ ] Upon submission, if valid data is submitted, form should close and review should be updated with new data without reloading the page.

## Delete Reviews

-   As a logged in user, I can delete my own ratings/reviews...

    -   so that I can remove my own content if I decide I'd like to

-   Acceptance Criteria:

    -   [ ] Each review should have a delete button at the bottom of the review, if they created the review.
    -   [ ] Reviews created by different users do not show a delete button.
    -   [ ] After clicking delete, a pop-up form with "Cancel" and "Delete" buttons.
    -   [ ] After clicking the "Cancel" button, or outside of the pop-up form, the form closes, and the review is still in place.
    -   [ ] After clicking the "Delete" button, the form closes, and the review deleted from the page without refreshing.

# 3) Artist Page

## Read Artist Profile

-   As a user (logged in or logged out) I can navigate to an artists page to view their profile and discography. 
-   From an artist page, I can select an album to view its details and play songs.

-   Acceptance Criteria:
    -   An artist's profile details are displayed on their artist page, and on albums by that artist.
        -   [ ] There is an artist name, location, image and optional bio displayed as a sidebar that shows on artist and associated album pages

## Create/Update Artist Page

-   As a logged in artist I can add and change my artist details to curate my digital brand/image.

-   Acceptance Criteria:
    -   [ ] When signing up as an artist, I must provide required information to a form/modal (Artist name, location, image)
    -   [ ] As a logged in artist, I can click an 'edit profile' button
    -   [ ] The 'edit profile' button will display a form/modal where I can update profile details (name, location, image, bio)


# 4. Music Player

-   As a user, I want to be able to select a song and have it play in the provided song player...
    -   so that I can listen to a song on a album
    
-   As a user, if I select another song while a song is currently playing in the song player, I want the old song to stop, and the new song to begin playing.
    -   so that I can easily switch between songs I want to listen to

-   Acceptance Criteria:
    -   [ ] The song player should be at the top of the album page.
    -   [ ] The song player should display the name of the song as well as basic information about the song.
    -   [ ] If no song is playing, the player should still be visible, just empty.

# 5. Songs

* As a artist I can add songs to existing album
  so I can have more fans for my artist page

Acceptance Criteria:

- [ ] On a artist page, there should be a button for adding song that has label "Add song"
- [ ] When I click on "Add song" button, a form pops for adding a new song
- [ ] In the form:
  - [ ]name, link, track number, drag drop list
  - [ ] There should be input for name
  - [ ] There should be input field for link for song
  - [ ] There should be "Cancel" button to close out the Add song form
  - [ ] There should be 'Submit' button to submit form to Add song on artist page

* As a artist I can update my songs detail
  so I can validate my song details

  Acceptance Criteria:

- [ ] On a artist page, there should be a button for updating song that has label "Update song"
- [ ] When I click on "Add song" button, a form pops for adding a new song
- [ ] In the form:
  - [ ] There should be input for name for updating
  - [ ] There should be input field for link for updating song link
  - [ ] There should be "Cancel" button to close out the Add song form
  - [ ] There should be 'Submit' button to submit form to Update song on artist page

* As a artist I can Delete my song

  Acceptance Criteria:

- [ ] On a artist page, there should be a button for deleting song that has label "Delete song"
- [ ] When I click on "Delete song" button, a form pops for deleting that song
- [ ] In the form:
  - [ ] There should be warning about "permanently deleting song"
  - [ ] There should be "Cancel" button to close out the Delete song form
  - [ ] There should be 'Delete' button to Delete song from Album

* As a User I can play song on album page
  so I can enjoy music while I am on artist album page

  Acceptance Criteria:

- [ ] On a artist page, there should be a music player which will have many buttons
- [ ] When I click on play button that particular song will be play
- [ ] When I click on pause button that song will stop
- [ ] When I click on next button that will play next song
