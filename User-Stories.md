## Register
### As an unauthorized user, I want to be able to create an account, so that I can use the application's services.
### Questions

* Will the user enter a username and an email to signup?
    * Both a username and email will be required
* Will we confirm their password during signup?
    * Yes
* What routes should we use for signup?
    * None, the signup form will be a modal that pops up when called upon
* Where should the user be redirected after signup?
    * The user will be redirected to the main Drinks page, where they can browse the selection of drinks available.
* Will we allow OAuth authentication via a third party?
    * Not yet
* What happens if the user with the username or email already exists?
    * The form will render the error upon submission.
* What happens if the user enters the wrong password confirmation?
    * The form will render the error upon submission.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and 
    * **When** I click on the `Register` button in the NavBar
    * **Then** there will be a form that pops up with an email, username, and password field with a "Register" button to submit the form.
2. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Register" button
    * **Then** at the top of the form, I will see a message `User with that username already exists` or `User with that email already exists`.
3. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Register" button,
    * **Then** at the top of the form, I will see a message `Password must be at least 6 characters long.`
4. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Register" button,
    * **Then** I will be redirected to the main Drinks page at `/drinks`
5. **Given** that I'm a user that just signed up
    * **When** I refresh the homepage at the `/drinks` route
    * **Then** I will still be logged in

## Login
### As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.
### Questions

* Will the user use a username or email address to log in?
    * User can use either their username or email address to log in.

### Acceptance Criteria

## Logout
### As an authorized user, I want to be able to log out of my account, so that I can hide my account information from the rest of the users on this device.
### Questions
### Acceptance Criteria

## Demo User
### As a prospective user who just wants to demo the functionality of The Juice Box, I want to be able to try out the site with a demo user login via a single click on the login and register forms, so that I can access The Juice Box without having to go through the trouble of creating a new account.
### Questions
### Acceptance Criteria

## See All Drinks
### As a logged in user, I want to be able to see all of the possible drinks, so I can choose one to make or drink.
### Questions
### Acceptance Criteria

## Create a Drink
### As a logged in user, I want to be able to create a new drink, so that I can share my drinks with everyone else.
### Questions
### Acceptance Criteria

## Delete a Drink
### As a logged in user, I want to be able to delete one of my drinks, so that I can clean up my creations.
### Questions
### Acceptance Criteria

## Update a Drink
### As a logged in user, I want to be able to edit one of my drinks, so that I can make it better.
### Questions
### Acceptance Criteria

## Create a Review for a Drink
### As a logged in user, I want to be able to create a review for a drink, so that I can share my opinions about the drink.
### Questions
### Acceptance Criteria

## See all Reviews for a Drink
### As a logged in user, I want to be able to see all the reviews for a drink, so that I can know what others think about it.
### Questions
### Acceptance Criteria

## Update one of your Reviews for a Drink
### As a logged in user, I want to be able to update one of my reviews for a drink, so that I can make it a better review.
### Questions
### Acceptance Criteria

## Delete one of your Reviews for a Drink
### As a logged in user, I want to be able to delete one of my reviews, so that I can remove an old review that I've changed my opinion on.
### Questions
### Acceptance Criteria

---

# Bonus

## See All Venues
### As a logged in user, I want to be able to see all the possible venues, so that I can choose one to go visit.
### Questions
### Acceptance Criteria

## Check In at a Venue
### As a logged in user, I want to be able to check in at a venue, so that I can share my experience.
### Questions
### Acceptance Criteria

## Create a Review for a Venue
### As a logged in user who has checked in at a venue, I want to be able to create a review for said venue, so that I can share my opinion of it.
### Questions
### Acceptance Criteria

## See All Reviews for a Venue
### As a logged in user, I want to be able to see all the reviews for a venue, so that I can better decide whether or not I should go there.
### Questions
### Acceptance Criteria

## Update one of your Reviews for a Venue
### As a logged in user, I want to be able to edit one of my reviews for a venue, so that I can share my updated opinion.
### Questions
### Acceptance Criteria

## Delete one of your Reviews for a Venue
### As a logged in user, I want to be able to delete one of my reviews for a venue, so that I can remove an old opinion.
### Questions
### Acceptance Criteria
