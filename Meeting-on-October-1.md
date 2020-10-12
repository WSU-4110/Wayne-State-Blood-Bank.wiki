Tia - Building the backend features needed for the Registration.
1. Create necessary tables required to store the information when a user registers
  * User details table
  * A view to store in the information of people who are willing to donate(Blood Donor list)
2. Backend validation
  * Check whether the email already exists in the system
  * Check whether the passwords follow the conditions 
3. Function to insert the data from the registration web page to the database
4. Function to add to the donor list if the donor gives consent for donating
5. Write the registration class.
6. Test the functions using Postman

Lloyd - Building the verification of email when a user signs up
1. Create a java class for sending emails
2. Create templates for emails
3. Connect the registration part with the verification part
4. Test the feature
5. Create an email account for our application

Jacob - Building the Login and Logout features
1. Create the tables required to store the account credentials
  * Account roles
  * Account Details
2. Storing the passwords securely, encryption
3. Functions to create accounts and store the account details in the database
4. Queries to delete the accounts
5. Queries to update the password
6. Session will ensure the user is logged out after inactivity
7. Check for the right username and password while the user login
8. Add roles for the accounts
9. When incorrect login, direct the user to the access-denied page
10. Function to create and remove verification tokens from the database

Kyle user interface for Login and Home page
1. Html code required for the webpage
2. check for passwords in the front end while a user login
3. Pop up message when the user inputs incorrect credentials
4. Use the necessary style and consistency for the web pages. CSS styling required
5. Set up the CSS required to make the web page flexible when opened up in different sized screens
6. Connect the back end with font-end

Khang Registration Web page
1. Html code for the user interface
2. Maintain the same style from the home page
3. Front end validation for the following things:
  * passwords when the user creates the account
  * Email format
  * Phone number format
4. Appropriate error messages should be implemented when the user inputs are invalid
5. Convert the user inputs to JSON objects and send them to the backend