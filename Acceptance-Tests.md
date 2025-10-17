## Acceptance Tests

### User Authentication

#### Register

Given the user is on the registration page <br>
When the users enters valid credentials <br>
And clicks the register button <br>
The user should see a successfull registration message <br>
And then the user should be redirected to the home page already logged in his account

Given the user is on the registration page <br>
When the users enters invalid credentials <br>
And clicks the register button <br>
The user should see a error message <br>
And then the user should remain in the same page

#### Login

Given the user is on the registration page <br>
When the users enters valid credentials <br>
And clicks the login button <br>
Then the user should be redirected to his profile page

Given the user is on the registration page <br>
When the users enters invalid credentials <br>
And clicks the login button <br>
The user should see a error message <br>
And then the user should remain in the same page

### User Profile

#### Accessing the Profile page

Given the user is not logged in <br>
When the user accesses his profile page <br>
Then the user should be redirected to the login page

####  Personal Information

Given the user is logged in <br>
When the user accesses his profile page <br>
Then the user should see his profile information

#### Edit Profile

Given the user is on his profile page <br>
When the user clicks in the edit button <br>
Then the user should be redirected to the 'Edit Profile' page <br>
And then the user should be able to edit his profile

#### Save Profile Changes

Given the user is editting his profile <br>
When the user clicks in the save button <br>
Then the user should be redirected to his profit page <br>
And then the user should see the updated information

### Courses Page

#### Content Visualization

Given the user is in the 'Courses' Page <br>
Then the user should see courses available

#### Search Bar Filter

Given the user in in the 'Courses' Page <br>
When the user types something the the search bar <br>
And then clicks the search button <br>
Then the user should see the filtered list of courses

#### Location Filter

Given the user in in the 'Courses' Page <br>
When the user clicks in the 'Location' filter button <br>
Then the user should see a popup window with the available locations which he can filter by

#### Apply Location Filter

Given the user in in the Location Filter Popup <br>
When the user checks some locations <br>
And then click in the 'Apply Filters' button <br>
Then the popup window should close <br>
And then the user should see the filtered courses

#### Program Type Filter

Given the user in in the 'Courses' Page <br>
When the user clicks in the 'Program Type' filter button <br>
Then the user should see a popup window with the available program types which he can filter by

#### Apply Program type Filter

Given the user in in the Program Type Filter Popup <br>
When the user checks some program types <br>
And then click in the 'Apply Filters' button <br>
Then the popup window should close <br>
And then the user should see the filtered courses