## ***Sign Up***
As an unregistered User, I want to create an account using a sign-up form. 
### **Acceptance Criteria**
### When I am on /signup page:
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] The user is redirected to an appropriate page (determined by the developer).
- [ ] The user has some indication that the user is now logged in. 

### When I submit invalid data on the /signup form:
- [ ] If the username/email already exists, the signup form fails
- [ ] A message is displayed to the end user indicating which fields are invalid. 
 


## ***Login Functionality***
As a User, I want to login with my previously created account so I can use the website via /login form. 
### **Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with a correct username and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to an appropriate page (determined by the developer).
- [ ] The user can visually identify they have been logged in by having their user picture displayed in the navigation bar. 

### When I submit invalid data on the /signup form:
- [ ] If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] A message is displayed to the end user indicating which fields are invalid. 


## ***Logout Functionality Complete***
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
### **Acceptance Criteria**
- [ ] A link/button appears in the user display menu for Log Out (only when logged in).
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



## ***Demo Login Functionality Complete***
As an unregistered user, I can use a Demo Account so that I can use the application without having to use the signup form.  
### **Acceptance Criteria**
- [ ] A link/button appears in the /login Form titled “Demo Login”  (only when logged out).
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.


## ***Friend Functionality Complete***
As a logged in user, I can view all other users and send them a friend request. I can also receive friend requests from others and choose to either accept or decline them.
### **Acceptance Critera**
- [ ] A button appears on the users page to add a user as a friend. If they are already friended or a request has already been sent, it tells the user.
- [ ] I can view my friend requests on my friends page and either accept or decline them with a click of a button.
- [ ] I can navigate to the friends page to see the users I am friends with.

## ***Challenges Functionality Complete***
As a logged in user, I can send word challenges to my friends. I can also edit or delete challenges I have sent but that have not yet been completed by my friends. Finally, I can view all word challenges that I have sent.
### **Acceptance Critera**
- [ ] A form is available to send challenges to my friends. I can select my friends from a dropdown menu and give them a valid 5-letter word from the dictionary.
- [ ] I can view all of the challenges I have sent to my friends easily on my profile page.
- [ ] I can easily edit the words I have sent to my friends or delete the challenge altogether.
- [ ] I can easily view which of my friends have completed, failed, or have not yet done the challenges I have sent them.

## ***Lists Functionality Complete***
As a logged in user, I can create a list of words for other users to play with.
### **Acceptance Critera**
- [ ] A form is available to easily create a new list.
- [ ] Once I have created a list, I can easily add new words to it.
- [ ] I also have the ability to update or delete words that I have added.
- [ ] I can view and choose to play from other users' lists.

## ***Game Functionality Complete***
As a logged in user, I can play a game of Wordcipher, either with a randomly generated word, from an existing word list, or from a challenge I have received from my friend.
- [ ] I can play a game of Wordcipher as soon as I log in by going to the home screen.
- [ ] I can play a game of Wordcipher using a word from a list that I have found in the list section.
- [ ] I can play a game of Wordcipher using a word that a friend has challenged me from.
- [ ] When playing, I am correctly notified of when a letter is in the actual word, and when a letter I have provided is in the correct location for the actual word.
- [ ] When I win, I am notified correctly with a popup. The same for when I lose.
