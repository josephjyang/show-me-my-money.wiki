# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
  * When I'm on the `/signup` page
    * I would like to be able to enter my email, username, first name, last name, and password on a sign-up form
    * I would like the site to log me in upon successful completion of the sign-up form 
      * So that I can access the site's functionality
  * When I enter invalid data on the sign-up form
    * I would like the site to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
      * So that I can try again without needing to refill forms I entered valid data into
## Log In
* As a registered and unauthorized user, I want to be able to log in via a log-in form
  * When I'm on the `/login` page
    * I would like to enter my username and password on a form 
    * After successful completion of the login form, I would like to be redirected to the user interface
      * So that I can access the site's functionality
  * When I enter invalid data
    * I would the site to inform me that I entered invalid data
      * So that I can try again
## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find button that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/signup` or `/login` page
    * I can click on a Demo User button to log in and allow me access as a normal user
      * So that I can test the site's features without needing to stop and enter credentials
## Log Out
* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar
  * While on any page of the site:
    * I can log out of my account and I would like to be redirected to the home page
      * So that I can easily log out to keep my information secure 

***
# Transactions
## Create Transactions
* As a logged-in user, I want to be able to create a new transaction 
  * When I'm on the `/pay` page 
    * I can initiate a new transaction
      * So that I can pay another user or request payment from them
## View Transactions
* As a logged-in user, I want to be able to view my transactions and those of my friends
  * When I'm on the `/feed` page
    * I can view recent transactions that my friends or I have been involved in
      * So that I can see the transaction details
## Update Transactions
* As a logged-in user, I want to be able to update transactions I created
  * When I am on the `/transactions/:id` page
    * I can update the content of the transaction
      * So that it is updated with the correct information

## Delete Transactions
* As a logged-in user, I want to be able to delete a transaction I created
  * When I am on the `/transactions/:id' page
    * I can delete the transaction
      * So that it's removed from my list of transactions

***
# Comments
## Write Comments
* As a logged-in user, I want to be able to write a new comment on a transaction
  * When I am on the `/transactions/:id' page
    * I can fill out a form to add a new comment
      * So that I can communicate with people who are viewing this transaction
## View Comments
* As a logged-in user, I want to be able to view comments on a transaction
  * When I am on the `/transactions/:id' page
    * I can see all of the comments for this transaction
      * So that I can communicate with people who have commented on this transaction
## Update Comments
* As a logged-in user, I want to be able to update a comment I've written
  * When I am on the `/transactions/:id' page
    * I can update a comment I've written
      * So that I can edit the comment as I desire
## Delete Comments
* As a logged-in user, I want to be able to delete a comment I've written
  * When I am on the `/transactions/:id' page
    * I can delete a comment I've written
      * So that I can remove the comment from the transaction

***
# Likes
## Add Likes
* As a logged-in user, I want to be able to like a transaction
  * When I am on the `/transactions/:id' page
    * I can like a transaction
      * So that I can show other users that I like it
## View Likes
* As a logged-in user, I want to be able to view the number of likes on a transaction
  * When I am on the `/transactions/:id' page
    * I can see how many likes a transaction has and if I have liked it myself
      * So that I can see how popular it is and if I've liked it
## Delete Likes
* As a logged-in user, I want to be able to remove my like from a transaction
  * When I am on the `/transactions/:id' page
    * I can unlike a transaction
      * So that I can remove the like from the transaction

***
# Friends
## Send Friend Requests
* As a logged-in user, I want to be able to send a friend request to another user
  * When I am on the `/users/:id' page
    * I can send the user a request to add them as a friend
      * So that I can add that user to my friend list and see their transactions
## Cancel Friend Requests
* As a logged-in user, I want to be able to cancel a friend request I've sent
  * When I am on the `/users/:id' page
    * I can cancel a friend request that I've sent to that user
      * So that I can cancel a friend request that I accidentally sent
## Approve Friend Requests
* As a logged-in user, I want to be able to approve a friend request I received
  * When I am on the `/feed' page
    * I can approve a friend request that I received
      * So that I can add that person to my list of friends
## Remove friends
* As a logged-in user, I want to be able to remove a friend from my list of friends
  * When I am on the `/users/:id' page
    * I can unfriend a friend
      * So that I can remove the user from my list of friends

***
# Search
## Transaction Search
* As a logged-in user, I want to be able to search for transactions
  * From the `/feed` page
    * I can enter a search term for transaction(s) I am trying to find
      * So that I can see all of the transactions that fit that criteria
## User Search
* As a logged-in user, I want to be able to search for users
  * From the `/feed` page
    * I can enter a search term for user(s) I am trying to find
      * So that I can find the user I am looking for