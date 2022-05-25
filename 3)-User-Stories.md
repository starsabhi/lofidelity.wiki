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

# 3) Collections

## Get Collections

-   As a registered user, I want to be able to access my collections when I go to "My Hikes" page...

    -   so ...

-   Acceptance Criteria:
    -   [ ] on the "My Hikes" page, the left side bar shows my collections, starting from the default:
        ```
        Collections [Edit]
        All (5)
        Want to hike (0)
        Planneed hikes (upcoming hikes) (0)
        Hiked (0)
        My custom hikes (0)
        [Button] to add collections
        ```
    -   [ ] On the center of the screen, it shows my completed hikes collection.
    -   [ ] When the user clicks on a collection name on the left menu, it will take them to that collection's page.
    -   [ ] I can save the same hike in multiple collections.

## Create Collections

-   Acceptance Criteria:
    -   [ ] When I click on the "Add Collection" button, a small div saying "Add a collection [input field] [Add button]" shows up without needing to refresh the page.
    -   [ ] I can type in less than 255 characters for the collection name.
    -   [ ] After I successfully created a collection, the "My collections" updates without needing to refresh page.
    -   [ ] If I submit a duplicate name, a message displays under the input field saying "Collection name already exists."

## Update Collections

-   Acceptance Criteria:
    -   [ ] There will be an edit link for all collections inside the My Hikes (Collection View) page in the left menu.
    -   [ ] After I clicked on the "Edit" link, I'll been taken to a page showing all my collections.
    -   [ ] On the Edit Collections page, there will be a delete button and "Rename" button.
    -   [ ] If I click on the "Rename" button, there is an input field pre-populated with the collection name. "Rename" Button is changed to "Update", and a "Cancel" button appears. The delete button is still there.
    -   [ ] If I enter an empty string, a string longer than 255 characters, or a duplicate name I get an alert message.
    -   [ ] After I pressed the "Update" button, the collection name is updated without needing to refresh page. The "Update" and "Cancel" buttons are replaced with the "Rename" button again.

## Delete Collections

-   Acceptance Criteria:
    -   [ ] when I am in the "Edit Collections" page, I can click the delete button to the right of the collection I want to delete.
    -   [ ] Upon clicking the delete button, a pop-up will let the user know how many hikes are in that collection.
    -   [ ] There will be a "Delete" and "Cancel" button.
    -   [ ] Upon clicking outside the pop-up form, or clicking the "Cancel" button, the form will close, and the hike will not be deleted.
    -   [ ] Upon clicking the "Delete" button, the form will close, and the collection is deleted without refreshing the page.
    -   [ ] Updated list of remaining collections is displayed to the user.

