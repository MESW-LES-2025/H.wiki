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