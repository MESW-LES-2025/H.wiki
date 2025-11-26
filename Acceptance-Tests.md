The **acceptance test cases** validate that the platform behaviour matches the **User Stories** defined in the requirements.  
Each test describes:

- The **user story** it covers
    
- The **preconditions** for the scenario
    
- The **steps** a user (or admin) performs
    
- The **expected result**, written in a way that is easy to validate
    

Together, these tests provide a clear **traceability path** from _requirements → behaviour → implementation_.

---

## 1. ATC-01: View About Us Page

* **Title:** View About Us Page
* **Preconditions:** User is on any page of the website

**Steps:**
1. Click the "About Us" link or menu entry

**Expected Result:** 
  * The About Us page loads and displays creator info.


## 2. ATC-02: Consult FAQs

* **Title:** Consult FAQs
* **Preconditions:** User is on any page of the website  

**Steps:**  
1. Click the “FAQs” link or menu entry  

**Expected Result:** 
  * The FAQs page loads and displays common questions and answers.


## 3. ATC-03: Cross-Device Access

* **Title:** Cross-Device Access
* **Preconditions:** User has an active account  

**Steps:**  
1. Log in using a desktop browser  
2. Verify functionality and layout  
3. Log out  
4. Log in using a mobile browser  
5. Verify functionality and layout  

**Expected Result:** 
  * Application functions correctly and displays properly on both devices.


# Unauthenticated User

## 1. ATC-04: View Landing Page

* **Title:** View Landing Page
* **Preconditions:** User is unauthenticated  

**Steps:**  
1. Navigate to the website URL  

**Expected Result:** 
  * The landing page loads and displays clear options and introductory content for new visitors.


## 2. ATC-05: Sign Up

* **Title:** Sign Up
* **Preconditions:** User is unauthenticated

**Steps:**  
1. Navigate to the registration/signup page  
2. Enter required information (name, email, password)  
3. Click **"Register"**  
**Expected Result:** 
  * A new user account is created. User is authenticated or redirected to login for verification.


## 3. ATC-06: Sign In

* **Title:** Sign In
* **Preconditions:** User is unauthenticated  

**Steps:**  
1. Navigate to login/sign-in page  
2. Enter valid credentials  
3. Click **"Login"**  

**Expected Result:** 
  * The user is authenticated and redirected to the authorized content/home page.


## 4. ATC-07: Recover Password

* **Title:** Recover Password
* **Preconditions:** User is on the login page
  
**Steps:**  
1. Click **"Forgot Password"**  
2. Enter registered email address  
3. Submit  

**Expected Result:** 
  * A password recovery email with a reset link is sent to the user’s email address.

## 5. ATC-08: Sign In using OAuth API

* **Title:** Sign In using OAuth API
* **Preconditions:** User is unauthenticated  

**Steps:**  
1. Navigate to Login page  
2. Click the **Google** or **Facebook** Sign In button  
3. Complete OAuth login flow on the provider's page  

**Expected Result:** 
  * User is authenticated and redirected to the authorized content/home page without creating a new account manually.


# Authenticated User

## 1. ATC-09: View Profile

* **Title:** View Profile
* **Preconditions:** User is authenticated and logged in  

**Steps:**  
1. Navigate to Profile page or link  
2. View profile details  

**Expected Result:** 
  * The user’s personal information is displayed accurately and completely for review and management.


## 2. ATC-10: Edit Profile

* **Title:** Edit Profile
* **Preconditions:** User is authenticated and on Profile page  

**Steps:**  
1. Click **"Edit Profile"**  
2. Change profile details (e.g., name, email, country)  
3. Click **"Save"**  

**Expected Result:** 
  * Profile information is updated in the system and immediately reflected on the profile page.


## 3. ATC-11: Log Out

* **Title:** Log Out
* **Preconditions:** User is authenticated and logged in  

**Steps:**  
1. Click **"Log Out"** button  

**Expected Result:** 
  * The user is logged out, session ends, and redirected to the login or landing page.


## 4. ATC-12: Delete Account

* **Title:** Delete Account
* **Preconditions:** User is authenticated and on profile/settings page  

**Steps:**  
1. Click **"Delete Account"**  
2. Confirm deletion in dialog  

**Expected Result:** 
  * The account is deleted or deactivated as per policies. User is logged out and cannot log in again with this account.


## 5. ATC-13: View Course List

* **Title:** View Course List
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Courses page  

**Expected Result:** 
  * All available courses are displayed in a clear, paginated list. Only logged-in users can access the page.


## 6. ATC-14: Search Course Name

* **Title:** Search Course Name
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Courses page  
2. Type in the text input.  
3. Click in the Apply Filters Button  

**Expected Result:** 
  * Course list should update in real time without needing to press buttons.


## 7. ATC-15: Apply Filters To Course List

* **Title:** Apply Filters To Course List
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Courses page  
2. Check the desired filters.  
3. Click in the Apply Filters Button  

**Expected Result:** 
  * Course list updates dynamically, displaying only courses that match the search and/or selected filters.


## 8. ATC-16: View University List

* **Title:** View University List
* **Preconditions:** Authenticated user
  
**Steps:**  
1. Navigate to Universities page  

**Expected Result:** 
  * All available universities are displayed in a clear, paginated list. Only logged-in users can access the page.


## 9. ATC-17: Search University Name

* **Title:** Search University Name
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Universities page  
2. Type in the text input.  

**Expected Result:** 
  * University list should update in real time without needing to press buttons.


## 10. ATC-18: Apply Filters To University List

* **Title:** Apply Filters To University List
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Universities page  
2. Enter search text or select filter criteria.  
3. Click in the Apply Filters Button  

**Expected Result:** 
  * Universities list updates dynamically, displaying only universities that match the search and/or selected filters.


## 11. ATC-19: View Scholarship List

* **Title:** View Scholarship List
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Scholarships page  

**Expected Result:** 
  * All available scholarships are displayed in a clear, paginated list. Only logged-in users can access the page.


## 12. ATC-20: Search Scholarship Name

* **Title:** Search Scholarship Name
* **Preconditions:** Authenticated user
  
**Steps:**  
1. Navigate to Scholarships page  
2. Type in the text input.  

**Expected Result:** 
  * Scholarship list should update in real time without needing to press buttons.


## 13. ATC-21: Apply Filters To Scholarship List

* **Title:** Apply Filters To Scholarship List
* **Preconditions:** Authenticated user  

**Steps:**  
1. Navigate to Scholarship page  
2. Enter search text or select filter criteria.  
3. Click in the Apply Filters Button  

**Expected Result:** 
  * Scholarship list updates dynamically, displaying only scholarships that match the search and/or selected filters.


## 14. ATC-22: View Course Details

* **Title:** View Course Details
* **Preconditions:** User is authenticated and on Courses page  

**Steps:**  
1. Click on a specific course item  
2. View course details including curriculum, requirements, and costs  

**Expected Result:** 
  * The course detail page displays comprehensive and accurate information aiding decision making.


## 15. ATC-23: View University Details

* **Title:** View University Details
* **Preconditions:** User is authenticated and on Universities page  

**Steps:**  
1. Click on a specific university  
2. View detailed information including programs, location, facilities, and contact info  

**Expected Result:** 
  * Detailed and accurate university information is displayed for the selected institution.


## 16. ATC-24: View Scholarship Details

* **Title:** View Scholarship Details
* **Preconditions:** User is authenticated and on Scholarships page 
 
**Steps:**  
1. Click on a specific scholarship  
2. View details including eligibility, deadlines, and award amounts  

**Expected Result:** 
  * Comprehensive and clear scholarship information is displayed for the selected scholarship.

## 17. ATC-24: View Reviews on Universities

* **Title:** View Reviews on Universities
* **Preconditions:** User is authenticated and on Universities page  

**Steps:**  
1. Click on a specific university  
2. Scroll to review section

**Expected Result:** 
  * Reviews are displayed for the corrrect university.

## 18. ATC-25: Add reviews on University

* **Title:** Add reviews on University
* **Preconditions:** User is authenticated and on Universities page 

**Steps:**  
1. Click on a specific university  
2. Scroll to review section
3. Write the review on the available field
4. Select the number of starts to the review
5. Click the "Post Review" button

**Expected Result:** 
  * Produced review can be seen in university page on the reviews section.

## 19. ATC-26: View favorites section on user profile page

* **Title:** View favorites section on user profile page
* **Preconditions:** User is authenticated and on profile page 

**Steps:**  
1. Scroll down to the favorites section

**Expected Result:** 
  * Favorites are displayed in cronological descendent order.

## 20. ATC-27: Add a course to favorites

* **Title:** Add a course to favorites
* **Preconditions:** User is authenticated and on course page

**Steps:**  
1. Get to a specific course page
2. CLick on the outlined heart button

**Expected Result:** 
  * The heart gets fully red and the course is added to the favorites list.

# Administrator

**TODO**
