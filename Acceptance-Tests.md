## Acceptance Tests

### User Authentication

#### Register

Given the user is on the registration page
When the users enters valid credentials
And clicks the register button
The user should see a successfull registration message
And then the user should be redirected to the home page already logged in his account

Given the user is on the registration page
When the users enters invalid credentials
And clicks the register button
The user should see a error message
And then the user should remain in the same page

#### Login

Given the user is on the registration page
When the users enters valid credentials
And clicks the login button
Then the user should be redirected to his profile page

Given the user is on the registration page
When the users enters invalid credentials
And clicks the login button
The user should see a error message
And then the user should remain in the same page

### User Profile

#### Accessing the Profile page

Given the user is not logged in
When the user accesses his profile page
Then the user should be redirected to the login page

####  Personal Information

Given the user is logged in
When the user accesses his profile page
Then the user should see his profile information

#### Edit Profile

Given the user is on his profile page
When the user clicks in the edit button
Then the user should be redirected to the 'Edit Profile' page
And then the user should be able to edit his profile

#### Save Profile Changes

Given the user is editting his profile
When the user clicks in the save button
Then the user should be redirected to his profit page
And then the user should see the updated information
