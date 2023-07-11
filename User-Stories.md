# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

### Group CRUD (GET, PUT, POST, DELETE)
* As a logged in user, I would like an easy to find and clear button titled "Create Group" which I can click on.
  * I want to be able to enter my group's name, description, images and select members for my new group.
  * Upon group creation, the group will appear on the left side of the main landing page under a dropdown.

  * When clicking on any one group, I want to be able to open the Group dashboard and view details of the group, with a history of group expenses right below.
  * On top of the group dashboard, I want to be able to click an "Edit Group" button and be able to edit the group's names, details, or associated picture. I would also like to be able to delete a group, given there are no unsettled expenses.

### Expenses CRUD (GET, POST, PUT, DELETE)
* As a logged in user who is part of a group, I would like to be able to navigate to the group's dashboard and enter a new expense.
* The expense modal will consist of inputting expense name, expense category, expense amount, and expense image. 
* Upon clicking submit, the expense will show up on the group dashboard with a status of settled/not settled (depending on whether or not all the group members have settled the debt)
* When clicking on "View Expense", a right panel will appear with the expense details and any associated comments.
*As the creator of the expense, I have the option to edit the expense details or delete the expense entirely.

### Payments CRUD (GET, POST)
* As a logged in user who is part of the group, I would like to be able to navigate to my personal dashboard to view a list of payments that are due (not settled) and past payments.
* I can settle the payment either on this page, or on the individual group page when clicking on the expense "Record Payment modal"
* This modal will prompt me to confirm the details of my payment and select the payment method (cash, venmo, direct deposit)

### Comments CRUD (GET, POST, PUT, DELETE)
* As a logged in user who is part of the group, I would like to be able to navigate to my group dashboard and view details of any expense.
* When clicking on "View Expense", I would like to see the expense details populate on a right panel on the page, along with the option to add a comment.
* Clicking "Add a Comment" will make a text input form appear, in which I can input my comment.
* Once comment is created, I would like to be able to edit or delete the comment.
* I am able to make multiple comments per expense.


### OPTIONAL
# Budget Summary CRUD (GET, POST, EDIT, DELETE)
* As a logged in user, I would like to be able to navigate to the Budget Summary button on the main page to view a page of my budgets for different categories.
* This page will, at a minimum, display a pie chart of percentage of my payments and how much I have allocated to different expense categories (food, housing, utilities etc).
* I would like to be able to add budgets for the different categories and set an amount for them (monthly).
* I would like the page to show me whether I have gone over budget for that selected category for the current month.



