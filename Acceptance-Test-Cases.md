# **Acceptance Test Cases**

The **acceptance test cases** validate that the system satisfies the user stories defined during requirements analysis.  
Each test describes a scenario from the user’s perspective and defines clear success criteria.



|**ID**|**User Story**|**Preconditions**|**Steps**|**Expected Result**|
|---|---|---|---|---|
|**ATC-01**|US-01 – Account Creation|User on registration page|1. Enter valid registration details2. Click "Register"|Account created successfully; user redirected to preferences|
|**ATC-02**|US-01 – Account Creation|User on registration page|1. Enter invalid registration details2. Click "Register"|Error message shown; account not created|
|**ATC-03**|US-02 – Login|User on login page|1. Enter valid credentials2. Click "Login"|User successfully logged in|
|**ATC-04**|US-02 – Login|User on login page|1. Enter invalid credentials2. Click "Login"|Error message displayed; user stays on login page|
|**ATC-05**|US-03 – Password Recovery|User on login page|1. Click "Forgot Password"2. Enter email3. Submit|Password recovery instructions sent|
|**ATC-06**|US-21 – Profile Editing|User logged in, on profile page|1. Click "Edit"2. Change data3. Save|Profile updated|
|**ATC-07**|US-20 – Change Password|User logged in, on settings page|1. Open change password2. Enter old & new password3. Save|Password changed|
|**ATC-08**|US-22 – Account Deletion|User logged in, on settings page|1. Click "Delete Account"2. Confirm deletion|Account deleted and data removed|
|**ATC-09**|US-09 – Search by Name|User on universities page|1. Type university name2. Click search|Matching universities displayed|
|**ATC-10**|US-14 – Filter by Location|User on search page|1. Select "City"2. Choose city3. Apply filter|Only universities in selected city shown|
|**ATC-11**|US-06 – Filter by Mobility|User on universities page|1. Select public transport filter2. Apply|Universities with mobility support shown|
|**ATC-12**|US-07 – Filter by Language|User on universities page|1. Select language2. Apply|Universities filtered by teaching language|
|**ATC-13**|US-10 – View University Page|User on universities page|1. Click university|Full university details shown|
|**ATC-14**|US-10 – View University Page|User on university page|1. Scroll to contact section|University contact details displayed|
|**ATC-15**|US-10 – View University Page|User on university page|1. Scroll to facilities section|Facilities displayed|
|**ATC-16**|US-08 – View Scholarships|User on university page|1. Open scholarship section|Scholarships displayed|
|**ATC-17**|US-12 – View Course List|User on university page|1. Scroll to course list section|All courses displayed|
|**ATC-18**|US-18 – Save Favorite University|User logged in|1. Click favorite icon|University added to favorites|
|**ATC-19**|US-19 – Manage Favorites|User logged in, favorites page|1. View list2. Add or remove items|Favorites list updated|
|**ATC-20**|US-15 – Write University Review|User logged in, on university page|1. Open review section2. Write review3. Submit|Review posted|
|**ATC-21**|US-16 – Read Reviews|User logged in, on university page|1. Open reviews section|Reviews displayed|
|**ATC-22**|US-17 – Manage Reviews|User logged in with existing reviews|1. Select review2. Edit or delete|Review updated or removed|
|**ATC-23**|US-15 – Search Course|User on homepage|1. Type “Engineering”2. Click search|List of engineering-related courses shown|
|**ATC-24**|US-04 – Filter by Cost of Living|User on courses page|1. Select cost-of-living filter2. Apply|Courses filtered by cost-of-living|
|**ATC-25**|US-05 – Filter by Country|User on courses page|1. Select country2. Apply|Courses filtered by selected country|
|**ATC-26**|US-11 – View Course Page|User on courses page|1. Click course|Detailed course page displayed|
|**ATC-27**|US-13 – View Admission Requirements|User on course page|1. Scroll to requirements|Admission requirements displayed|
|**ATC-28**|US-11 – View Course Page|User on course page|1. Scroll to fees|Tuition fees displayed|
|**ATC-29**|US-11 – View Course Page|User on course page|1. Scroll to schedule|Duration and start dates displayed|
|**ATC-30**|US-11 – View Course Page|User on course page|1. Scroll to career prospects|Career prospects shown|
|**ATC-31**|US-16 – Save Course Favorite|User logged in|1. Open course page2. Click “Add to favourites”|Course added to favorites|
|**ATC-32**|US-28 – Predictive Analytics|Premium user logged in|1. Access analytics page|Predictive analytics displayed|
|**ATC-33**|US-29 – Personalized Suggestions|Premium user logged in|1. Open dashboard recommendations|Personalized suggestions shown|
|**ATC-34**|US-23 – Manage University Data|Admin logged in|1. Add or edit university2. Save|University updated|
|**ATC-35**|US-24 – Manage Course Data|Admin logged in|1. Edit course data2. Save|Course updated on public catalog|
|**ATC-36**|US-25 – Moderate Reviews|Admin in moderation page|1. Select flagged reviews2. Approve or remove|Review moderated|
|**ATC-37**|US-27 – Manage Taxonomies|Admin logged in on taxonomy panel|1. Add or edit taxonomy value2. Save|Updated taxonomies appear across platform|
|**ATC-38**|US-26 – Manage User Accounts|Admin logged in|1. Disable a user account|User cannot log in anymore|
|**ATC-39**|US-28/US-29 – Premium Access Restriction|User not premium|1. Try to access premium page|User sees upgrade screen|
|**ATC-40**|US-29 – Personalized Suggestions|Premium user logged in|1. Change preferences2. Refresh suggestions|Recommendations update immediately|
|**ATC-41**|US-26/US-27 – Admin Audit Logging|Admin performs action|1. Add/edit data|Audit log entry created|
|**ATC-42**|US-16 – Save Favorite Course|Logged user with favourite|1. Remove favourite|Course removed from list|
|**ATC-43**|US-13 – View Admission Requirements|User on course page|1. Requirements missing|“No requirements available” displayed|
|**ATC-44**|All US with backend calls|Application running|1. Backend error simulated|UI shows friendly error; no crash|


**Outcome:**  
Each acceptance test verifies a distinct functional behaviour of the platform, ensuring traceability between **requirements** and **delivered features**.
