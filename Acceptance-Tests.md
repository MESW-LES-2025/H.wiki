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

| ID | User Story | Title | Preconditions | Steps | Expected Result |
|----|------------|-------|---------------|-------|-----------------|
| ATC-01 | US01 | View About Us Page | User is on any page of the website | 1. Click the “About Us” link or menu entry | The About Us page loads and displays creator info. |
| ATC-02 | US02 | Consult FAQs | User is on any page of the website | 1. Click the “FAQs” link or menu entry | The FAQs page loads and displays common questions and answers.|
| ATC-03 | US03 | Cross-Device Access  | User has an active account | 1. Log in using a desktop browser <br> 2. Verify functionality and layout <br>3. Log out <br>4. Log in using a mobile browser <br> 5. Verify functionality and layout | Application functions correctly and displays properly on both devices. |
| ATC-04 | US04 | View Landing Page  | User is unauthenticated | 1. Navigate to the website URL | The landing page loads and displays clear options and introductory content for new visitors. |
| ATC-05 | US05 | Sign Up | User is unauthenticated | 1. Navigate to the registration/signup page <br>2. Enter required information (name, email, password) <br>3. Click **"Register"**| A new user account is created. <br>User is authenticated or redirected to login for verification. |
| ATC-06 | US06 | Sign In | User is unauthenticated | 1. Navigate to login/sign-in page <br> 2. Enter valid credentials <br> 3. Click **"Login"** | The user is authenticated and redirected to the authorized content/home page. |
| ATC-07 | US07 | Recover Password | User is on the login page | 1. Click **"Forgot Password"** <br> 2. Enter registered email address <br> 3. Submit | A password recovery email with a reset link is sent to the user’s email address. |
| ATC-08 | US08 | Sign In using OAuth API | User is unauthenticated | 1. Navigate to Login page <br>2. Click the **Google** or **Facebook** Sign In button <br>3. Complete OAuth login flow on the provider's page | User is authenticated and redirected to the authorized content/home page without creating a new account manually. |
| ATC-09 | US09 | View Profile | User is authenticated and logged in | 1. Navigate to Profile page or link <br> 2. View profile details | The user’s personal information is displayed accurately and completely for review and management. |
| ATC-10 | US10 | Edit Profile | User is authenticated and on Profile page | 1. Click **"Edit Profile"** <br> 2. Change profile details (e.g., name, email, country) <br> 3. Click **"Save"** | Profile information is updated in the system and immediately reflected on the profile page. |
| ATC-11 | US11 | Log Out | User is authenticated and logged in | 1. Click **"Log Out"** button | The user is logged out, session ends, and redirected to the login |
| ATC-12 | US12 | Delete Account | User is authenticated and on profile/settings page | 1. Click **"Delete Account"** <br> 2. Confirm deletion in dialog                                    | The account is deleted or deactivated as per policies. User is logged out and cannot log in again with this account. |
| ATC-13 | US13 | View Course List | Authenticated user | 1. Navigate to Courses page | All available courses are displayed in a clear, paginated list. Only logged-in users can access the page. |
| ATC-14 | US13 | Search Course Name | Authenticated user | 1. Navigate to Courses page <br> 2. Type in the text input. <br> 3. Click in the Apply Filters Button | Course list should update in real time without needing to press buttons. |
| ATC-15 | US13 | Apply Filters To Course List | Authenticated user | 1. Navigate to Courses page <br> 2. Check the desired filters. <br> 3. Click in the Apply Filters Button | Course list updates dynamically, displaying only courses that match the search and/or selected filters. |
| ATC-16 | US14 | View University List | Authenticated user | 1. Navigate to Universities page | All available universities are displayed in a clear, paginated list. Only logged-in users can access the page. |
| ATC-17 | US14 | Search University Name | Authenticated user | 1. Navigate to Universities page <br> 2. Type in the text input. <br>  | Universitiy list should update in real time without needing to press buttons. |
| ATC-18 | US14 | Apply Filters To Scholarship List | Authenticated user | 1. Navigate to Universities page <br> 2. Enter search text or select filter criteria. <br> 3. Click in the Apply Filters Button | Course list updates dynamically, displaying only universities that match the search and/or selected filters. |
| ATC-19 | US15 | View Scholarship List | Authenticated user | 1. Navigate to Scholarships page | All available scholarships are displayed in a clear, paginated list. Only logged-in users can access the page. |
| ATC-20 | US15 | Search University Name | Authenticated user | 1. Navigate to Scholarships page <br> 2. Type in the text input. <br>  | Scholarship list should update in real time without needing to press buttons. |
| ATC-21 | US15 | Apply Filters To Scholarship List | Authenticated user | 1. Navigate to Scholarship page <br> 2. Enter search text or select filter criteria. <br> 3. Click in the Apply Filters Button | Scholarship list updates dynamically, displaying only scholarships that match the search and/or selected filters. |
| ATC-22 | US16 | View Course Details | User is authenticated and on Courses page | 1. Click on a specific course item <br> 2. View course details including curriculum, requirements, and costs | The course detail page displays comprehensive and accurate information aiding decision making.
| ATC-23 | US17 | View University Details | User is authenticated and on Universities page | 1. Click on a specific university <br> 2. View detailed information including programs, location, facilities, and contact info | Detailed and accurate university information is displayed for the selected institution. |
| ATC-24 | US18 | View Scholarship Details | User is authenticated and on Scholarships page | 1. Click on a specific scholarship <br> 2. View details including eligibility, deadlines, and award amounts | Comprehensive and clear scholarship information is displayed for the selected scholarship. |
---
