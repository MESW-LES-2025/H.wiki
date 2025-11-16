# **Acceptance Test Cases**

The **acceptance test cases** validate that the platform behaviour matches the **User Stories** defined in the requirements.  
Each test describes:

- The **user story** it covers
    
- The **preconditions** for the scenario
    
- The **steps** a user (or admin) performs
    
- The **expected result**, written in a way that is easy to validate
    

Together, these tests provide a clear **traceability path** from _requirements → behaviour → implementation_.

---

## **1. Acceptance Test Catalogue**

|**ID**|**User Story**|**Preconditions**|**Steps**|**Expected Result**|
|---|---|---|---|---|
|**ATC-01**|US-01 – Account Creation|User is on the registration page|1. Enter valid registration details (name, email, password)  <br>2. Click **"Register"**|A new account is created and stored in the system.  <br>The user is redirected to a page with their preferences or profile.|
|**ATC-02**|US-01 – Account Creation|User is on the registration page|1. Enter invalid or incomplete registration data (e.g. missing email, weak password)  <br>2. Click **"Register"**|The account is **not** created.  <br>A clear error message is displayed explaining what is wrong.|
|**ATC-03**|US-02 – Login|User is on the login page; account already exists|1. Enter valid credentials (email/username and password)  <br>2. Click **"Login"**|The login succeeds.  <br>The user is redirected to the main/home page and is considered authenticated.|
|**ATC-04**|US-02 – Login|User is on the login page|1. Enter invalid credentials  <br>2. Click **"Login"**|The login fails.  <br>An error message is displayed and the user remains on the login page.|
|**ATC-05**|US-03 – Password Recovery|User is on the login page|1. Click **"Forgot Password"**  <br>2. Enter a valid registered email  <br>3. Submit the form|A password recovery email is sent to the provided address (or a confirmation message indicates that instructions were sent).|
|**ATC-06**|US-21 – Profile Editing|User is logged in and on their profile page|1. Click **"Edit Profile"**  <br>2. Change personal data (e.g. name, country)  <br>3. Click **"Save"**|The profile is updated in the database.  <br>The new information is displayed immediately on the profile page.|
|**ATC-07**|US-20 – Change Password|User is logged in and on settings/profile page|1. Open **"Change Password"** section  <br>2. Enter current password and new valid password  <br>3. Click **"Save"**|The password is updated successfully.  <br>Subsequent logins require the new password.|
|**ATC-08**|US-22 – Account Deletion|User is logged in and on settings/profile page|1. Click **"Delete Account"**  <br>2. Confirm the deletion in the confirmation dialog|The account is deleted or deactivated according to the rules.  <br>The user is logged out and no longer able to log in with that account.|
|**ATC-09**|US-09 – Search by Name|User is on the universities listing/search page|1. Type a valid university name in the search bar  <br>2. Click **"Search"**|The results list shows only universities whose name matches or contains the search text.|
|**ATC-10**|US-14 – Filter by Location|User is on the search page with universities available|1. Open the **Location/City** filter  <br>2. Select a city (e.g. "Lisbon")  <br>3. Apply filters|Only universities located in the selected city are displayed in the results list.|
|**ATC-11**|US-06 – Filter by Mobility|User is on the universities listing page|1. Enable the **"Public Transport / Mobility"** filter  <br>2. Apply filters|The list displays only universities that have mobility/public transport options marked as available.|
|**ATC-12**|US-07 – Filter by Language|User is on the universities listing page|1. Open the **Language** filter  <br>2. Select a teaching language (e.g. "English")  <br>3. Apply filters|Only universities that offer programmes in the selected language are shown.|
|**ATC-13**|US-10 – View University Page|User is on the universities listing/search page|1. Click on a university card or link|The university detail page is displayed, showing name, location, summary information and navigation to other sections.|
|**ATC-14**|US-10 – View University Page|User is on a university detail page|1. Scroll or navigate to the **Contact** section|The university contact details (email, website, phone or similar) are clearly displayed.|
|**ATC-15**|US-10 – View University Page|User is on a university detail page|1. Scroll or navigate to the **Facilities/Campus** section|Information about campus facilities (e.g. library, labs, residences, sports) is displayed.|
|**ATC-16**|US-08 – View Scholarships|User is on a university page that has scholarships configured|1. Open the **Scholarships** section/tab|The available scholarships linked to that university are displayed with basic details.|
|**ATC-17**|US-12 – View Course List (Per University)|User is on a university detail page|1. Scroll or navigate to the **Courses** section|The list of courses offered by that university is displayed.|
|**ATC-18**|US-18 – Save Favorite University|User is logged in and viewing a university|1. Click the **"Favorite"** or heart icon on the university|The university is added to the user's favourites list.  <br>The icon state changes (e.g. filled heart).|
|**ATC-19**|US-19 – Manage Favorites|User is logged in and on the favorites page|1. View the favourites list  <br>2. Remove one university from favorites|The selected university is removed from the list and no longer appears as favourite.|
|**ATC-20**|US-15 – Write University Review|User is logged in and on a university page|1. Open the **Reviews** section  <br>2. Write a textual review (and rating if applicable)  <br>3. Click **"Submit"**|The new review is saved and appears in the list of reviews for that university.|
|**ATC-21**|US-16 – Read Student Reviews|User is on a university page with existing reviews|1. Open the **Reviews** section|The reviews previously submitted by other users are listed and readable.|
|**ATC-22**|US-17 – Manage Reviews|User is logged in and has at least one review|1. Open **My Reviews** or the university reviews section  <br>2. Select an existing review  <br>3. Edit the text and save, or choose delete|If edited, the review text is updated.  <br>If deleted, the review disappears from the list.|
|**ATC-23**|US-23 – Search Course|User is on the homepage or course search page|1. Type a course-related term (e.g. "Engineering") in the search bar  <br>2. Click **"Search"**|The system displays a list of courses related to the search term.|
|**ATC-24**|US-04 – Filter by Cost of Living|User is on the courses search page|1. Open the **Cost of Living** filter  <br>2. Select a range or category  <br>3. Apply filters|Only courses in locations whose cost of living matches the selected range are shown.|
|**ATC-25**|US-05 – Filter by Country|User is on the courses search page|1. Open the **Country** filter  <br>2. Select a country  <br>3. Apply filters|Only courses associated with institutions in the selected country are displayed.|
|**ATC-26**|US-11 – View Course Page|User is on the course list or search page|1. Click on a course item|The course detail page is displayed, including main information fields.|
|**ATC-27**|US-13 – View Admission Requirements|User is on a course detail page|1. Scroll or navigate to the **Admission Requirements** section|The admission requirements are clearly displayed (grades, prerequisites, language level, etc.).|
|**ATC-28**|US-11 – View Course Page|User is on a course detail page|1. Scroll or navigate to the **Fees** section|Tuition fees and, if applicable, additional costs are displayed.|
|**ATC-29**|US-11 – View Course Page|User is on a course detail page|1. Scroll or navigate to the **Schedule / Duration** section|Course duration, start dates and/or academic calendar information are shown.|
|**ATC-30**|US-11 – View Course Page|User is on a course detail page|1. Scroll or navigate to the **Career Prospects** section|Information about potential career paths and job roles is displayed.|
|**ATC-31**|US-16 – Save Course Favourite|User is logged in and viewing a course page|1. Click **"Add to favourites"** on the course|The course is added to the user’s favourites list for later access.|
|**ATC-32**|US-28 – Predictive Analytics (Premium)|User is logged in as a premium user|1. Navigate to the **Analytics** or **Premium Dashboard** page|Predictive analytics (e.g. admission chances, fit scores) are displayed for the user.|
|**ATC-33**|US-29 – Personalized Suggestions (Premium)|User is logged in as a premium user|1. Open the **Recommended Courses / Suggestions** section|A list of courses tailored to the user’s profile, preferences and activity is displayed.|
|**ATC-34**|US-23 – Manage University Data (Admin)|User is logged in with administrator role and on the admin dashboard|1. Open **University Management**  <br>2. Add a new university or edit an existing one  <br>3. Save changes|The university is created or updated.  <br>The changes are reflected in the public catalogue.|
|**ATC-35**|US-24 – Manage Course Data (Admin)|User is logged in as admin|1. Open **Course Management**  <br>2. Edit course data (e.g. name, fees, duration)  <br>3. Save|The course information is updated and appears correctly on the public course page.|
|**ATC-36**|US-25 – Moderate Reviews (Admin)|User is logged in as admin and on the moderation panel|1. View list of flagged or pending reviews  <br>2. Approve an acceptable review  <br>3. Remove an inappropriate review|Approved reviews remain visible to users.  <br>Removed reviews disappear from the public interface.|
|**ATC-37**|US-27 – Manage Taxonomies (Admin)|User is logged in as admin and on the taxonomy configuration page|1. Add a new taxonomy value (e.g. new language or area)  <br>2. Save  <br>3. Edit an existing taxonomy value|New values become available as options in filters and forms.  <br>Edited values propagate safely in the UI.|
|**ATC-38**|US-26 – Manage User Accounts (Admin)|User is logged in as admin|1. Open **User Management**  <br>2. Select a user  <br>3. Click **"Disable account"**|The selected user is marked as disabled and can no longer log in.|
|**ATC-39**|US-28 / US-29 – Premium Access Restriction|User is logged in as a non-premium user|1. Attempt to open a premium-only page (analytics or suggestions)|Access to the premium content is blocked.  <br>An upgrade or subscription prompt is displayed.|
|**ATC-40**|US-29 – Personalized Suggestions (Update)|User is logged in as premium and has existing preferences|1. Change profile preferences (e.g. preferred country or area)  <br>2. Refresh the suggestions page|The recommended courses list is updated to reflect the new preferences.|
|**ATC-41**|US-26 / US-27 – Admin Audit Logging|User is logged in as admin|1. Perform an admin action (e.g. edit course or taxonomy)  <br>2. Save changes|An audit entry is recorded (in log or audit table) with action type, timestamp and admin ID.|
|**ATC-42**|US-16 – Save Favorite Course (Removal)|User is logged in and has at least one favourite course|1. Open favourites list  <br>2. Click **"Remove"** on a course|The selected course is removed from favourites and no longer appears in the list.|
|**ATC-43**|US-13 – View Admission Requirements (No Data)|User is on a course detail page where requirements are missing in the database|1. Open the **Admission Requirements** section|A clear message such as **“No admission requirements available”** is displayed instead of a broken layout.|
|**ATC-44**|All US that rely on backend calls|Application is running; backend returns an error for a given operation|1. Trigger an action that depends on the backend (e.g. search, save favourite) while simulating a backend error|The UI displays a friendly error message (e.g. “Something went wrong, please try again later”) and does **not** crash.|

---
