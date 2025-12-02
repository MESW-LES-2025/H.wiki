The acceptance test cases validate that the platform behaviour matches the **User Stories** defined in the requirements.  
Each test specifies:

- The **User Story** it covers
    
- The **actor** involved
    
- The **preconditions**
    
- The **steps**
    
- The **expected result**, written in a verifiable way (Given / When / Then style)
    

Together, these tests provide a clear traceability path from **requirements → behaviour → implementation**.

---

# 0. Coverage overview

| ATC ID | User Story | Name | Actor |
|--:|---|---|---|
| [ATC-01](#atc-01--view-about-us-page) | US01 | View About Us Page | Any user |
| [ATC-02](#atc-02--consult-faqs) | US02 | Consult FAQs | Any user |
| [ATC-03](#atc-03--cross-device-access) | US03 | Cross-Device Access | Any user |
| [ATC-04](#atc-04--view-landing-page) | US04 | View Landing Page | Unauthenticated |
| [ATC-05](#atc-05--sign-up-with-valid-data) | US05 | Sign Up with valid data | Unauthenticated |
| [ATC-06](#atc-06--sign-up-with-existing-email) | US05 | Sign Up with existing email | Unauthenticated |
| [ATC-07](#atc-07--sign-in-with-valid-credentials) | US06 | Sign In with valid credentials | Unauthenticated |
| [ATC-08](#atc-08--sign-in-with-invalid-password) | US06 | Sign In with invalid password | Unauthenticated |
| [ATC-09](#atc-09--recover-password) | US07 | Recover Password | Unauthenticated |
| [ATC-10](#atc-10--sign-in-using-oauth) | US08 | Sign In using OAuth | Unauthenticated |
| [ATC-11](#atc-11--view-profile) | US09 | View Profile | Authenticated |
| [ATC-12](#atc-12--edit-profile) | US10 | Edit Profile | Authenticated |
| [ATC-13](#atc-13--log-out) | US11 | Log Out | Authenticated |
| [ATC-14](#atc-14--delete-account) | US12 | Delete Account | Authenticated |
| [ATC-15](#atc-15--view-courses-page) | US13 | View Courses Page | Authenticated |
| [ATC-16](#atc-16--search-courses-by-name) | US13 | Search Courses by name | Authenticated |
| [ATC-17](#atc-17--filter-courses) | US13 | Filter Courses | Authenticated |
| [ATC-18](#atc-18--view-universities-page) | US14 | View Universities Page | Authenticated |
| [ATC-19](#atc-19--search-universities-by-name) | US14 | Search Universities by name | Authenticated |
| [ATC-20](#atc-20--filter-universities) | US14 | Filter Universities | Authenticated |
| [ATC-21](#atc-21--view-scholarships-page) | US15 | View Scholarships Page | Authenticated |
| [ATC-22](#atc-22--search-scholarships) | US15 | Search Scholarships | Authenticated |
| [ATC-23](#atc-23--filter-scholarships) | US15 | Filter Scholarships | Authenticated |
| [ATC-24](#atc-24--view-course-details) | US16 | View Course Details | Authenticated |
| [ATC-25](#atc-25--view-university-details) | US17 | View University Details | Authenticated |
| [ATC-26](#atc-26--view-scholarship-details) | US18 | View Scholarship Details | Authenticated |
| [ATC-27](#atc-27--view-reviews) | US19 | View Reviews | Authenticated |
| [ATC-28](#atc-28--add-review) | US19 | Add Review | Authenticated |
| [ATC-29](#atc-29--view-favorites-in-profile) | US20 | View Favorites in Profile | Authenticated |
| [ATC-30](#atc-30--add-to-favorites) | US20 | Add to Favorites | Authenticated |
| [ATC-31](#atc-31--manage-users) | ADM01 | Manage Users | Admin |
| [ATC-32](#atc-32--reset-user-password) | ADM02 | Reset User Password | Admin |
| [ATC-33](#atc-33--manage-universities) | ADM03 | Manage Universities | Admin |
| [ATC-34](#atc-34--manage-courses) | ADM04 | Manage Courses | Admin |
| [ATC-35](#atc-35--manage-scholarships) | ADM05 | Manage Scholarships | Admin |
| [ATC-36](#atc-36--view-analytics-dashboard) | ADM06* | View Analytics Dashboard | Admin |
| [ATC-37](#atc-37--access-premium-features) | PREM01 | Access Premium Features | Premium user |
| [ATC-38](#atc-38--cancel-premium-subscription) | PREM02 | Cancel Premium Subscription | Premium user |


* ADM06 is the analytics dashboard story (to avoid duplicate ADM05).

---

# 1. Generic User (public information)

## **ATC-01 – View About Us Page (US01)**

**User Story:** [US01 – View About Us Page](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?filterQuery=&pane=issue&itemId=142036887&issue=MESW-LES-2025%7CH%7C102)  
**Actor:** Any user (authenticated or unauthenticated)  
**Goal:** Access clear information about Lernia’s mission, creators and contact references.


### **Preconditions**

**P1** A deployed and reachable instance of the Lernia web application exists at the base URL.  
**P2** The user has a modern web browser with internet access.  
**P3** The application header or footer contains an accessible navigation link labelled “About Us”.  
**P4** The About Us page information is correctly stored and loaded from the backend.


### **Steps**

1. The user opens a web browser.
    
2. The user enters the Lernia base URL in the browser’s address bar and confirms.
    
3. The landing page loads and all main components become visible (header, main content, footer).
    
4. The user locates the “About Us” item in the header or footer navigation.
    
5. The user clicks the “About Us” link.
    


### **Expected Results**

**ER1** The landing page renders successfully, without errors.  
**ER2** The “About Us” link is visible, accessible and clickable.  
**ER3** The About Us page displays the following information:  
  **ER3.1** A summary of Lernia’s mission or purpose  
  **ER3.2** Information about the team or organisation behind the platform  
  **ER3.3** At least one valid contact or reference link


### **Postconditions**

**PC1** No persistent data in the system is created, modified or deleted as a result of this interaction.  
**PC2** The user can navigate away from the About Us page using the website’s main navigation or the browser’s Back button, without errors.


### **BDD Scenario – ATC-01: View About Us Page (US01)**

```gherkin
Scenario: Successful access to the About Us page

Given the Lernia web application is accessible at the base URL
And the user has a web browser with internet access
And the About Us content is configured and available in the system

When the user opens the Lernia base URL
And the landing page finishes loading
And the user clicks the "About Us" link in the header or footer

Then the system navigates to the About Us page
And the page displays a description of Lernia’s mission or purpose
And the page displays information about the team or organisation
And the page displays at least one contact or reference link
And no persistent data is changed in the system
```

---

## **ATC-02 – Consult FAQs (US02)**

**User Story:** US02 – Consult FAQs  
**Actor:** Any user (authenticated or unauthenticated)  
**Goal:** Access frequently asked questions with clear and reliable answers.


### **Preconditions**

**P1** The user is currently on any Lernia page (such as the landing page, login page, explore page or course listings).  
**P2** The header or footer of the current page includes a visible navigation link labelled “FAQ”, “FAQs” or “Help / FAQ”.  
**P3** The FAQ page is configured in the system and accessible through that navigation link.  
**P4** At least one FAQ entry exists, containing a question and its corresponding answer.


### **Steps**

1. The user verifies that the header or footer of the current page is visible.
    
2. The user locates the navigation item labelled “FAQ”, “FAQs” or “Help / FAQs”.
    
3. The user clicks the FAQ link.
    
4. The FAQ page loads fully in the browser.
    
5. The user scrolls through the list of frequently asked questions and their answers.
    

### **Expected Results**

**ER1** After step 3, the browser successfully navigates to the FAQ page (URL includes “/faq”).

**ER2** After step 4:  
 **ER2.1** A list of FAQ entries is displayed.  
 **ER2.2** Each entry includes a clearly identifiable question and a corresponding answer.

**ER3** After step 5:  
 **ER3.1** All questions and answers are legible, with adequate font size, contrast and spacing.  
 **ER3.2** If the FAQ uses expand-and-collapse (accordion) components, these operate correctly without visual glitches.


### **Postconditions**

**PC1** No business data is created, updated or deleted by viewing the FAQ page.  
**PC2** The user can navigate to other pages via the FAQ page links (for example “Create Account” or “Contact Support”), or use the browser’s Back button without inconsistencies.


### **BDD Scenario – ATC-02: Consult FAQs (US02)**

```gherkin
Scenario: Successful consultation of FAQs

Given the user is on any page of the Lernia website
And a "FAQ" or "Help / FAQs" link is visible
And the FAQ page contains at least one question and answer

When the user clicks the "FAQ" link
And the FAQ page loads successfully

Then the FAQ page is displayed
And the page shows a list of FAQ entries
And each entry displays a clear question and its corresponding answer
And all content is readable on desktop
And no business data is changed in the system
```

---

## **ATC-03 – Cross-Device Access (US03)**

**User Story:** US03 – Cross-Device Access  
**Actor:** Any user with an account  
**Goal:** Verify that Lernia behaves correctly and consistently across desktop and mobile environments.

### **Preconditions**

**P1** A valid user account exists with the following credentials:  
• Email: test.user@lernia.com  
• Password: ValidPass123!

**P2** The login functionality is fully operational.

**P3** The following pages are implemented and accessible:  
• Landing / Explore page  
• Courses page  
• Universities page  
• Profile page

**P4** The frontend supports responsive behaviour, adapting to different screen sizes.


### **Steps**

1. On a desktop browser, the user opens the Lernia base URL.
    
2. The user selects the “Log in” option from the header or landing page.
    
3. The user enters the credentials:  
     • Email: test.user@lernia.com  
     • Password: ValidPass123!
    
4. The user clicks the “Login” button to authenticate.
    
5. After logging in, the user navigates sequentially through the following pages:  
     **5.1** Landing / Explore page (confirm visibility if redirected automatically).  
     **5.2** Courses page via the main navigation.  
     **5.3** Universities page via the main navigation.  
     **5.4** Profile page via the main navigation.
    
6. On each page, the user interacts briefly with the interface:  
     • Scrolls through the content.  
     • Opens a course or university card to view details (where applicable).  
     • Returns using the navigation menu or browser Back button.
    
7. The user logs out using the “Log out” action available in the header or profile menu.
    
8. The user confirms successful redirection to the landing or login page.
    


### **Expected Results**

**ER1** All pages visited load correctly on a desktop browser.  
**ER2** The layout adjusts properly for desktop resolution, with no broken or overlapping interface elements.  
**ER3** All user data displayed (such as profile information or favourites) remains consistent across devices.  
**ER4** Logging out successfully terminates the session and redirects the user appropriately.


### **Postconditions**

**PC1** At the end of the test, the user is either logged in on the device that ends the session flow or logged out on all devices if the test includes explicit logout.  
**PC2** No unexpected side effects occur, such as duplicated accounts, corrupted profile information or inconsistent favourites due to device switching.


### **BDD Scenario – ATC-03: Cross-Device Access (US03)**

```gherkin
Scenario: Successful cross-device access and navigation

Given an account exists with email "test.user@lernia.com" and password "ValidPass123!"
And the user has access to a desktop browser
And the Lernia platform is available

When the user logs in on the desktop browser using valid credentials
And the user navigates through the Landing, Courses, Universities and Profile pages
And the user logs out

Then all pages display correctly on desktop without layout issues
And navigation works without errors
And the session ends successfully
```

---

# Unauthenticated User

# **ATC-04 – View Landing Page (US04)**

### **User Story:** US04 – As an unauthenticated user, I want to view the landing/home page so that I understand what Lernia offers and how to proceed.

**Actor:** Unauthenticated user  
**Goal:** Confirm that the public landing page loads and displays correct content for first-time or logged-out users.

---

## **Preconditions**

- P1: The user is _not authenticated_ (no active session/token stored).
    
- P2: The Lernia base URL is reachable (no downtime, DNS issues, or maintenance mode).
    
- P3: Browser cache does not contain stale authenticated session (or force-clear session tokens).
    
- P4: Landing page content is deployed in frontend (high-level summary text + CTAs).
    

---

## **Steps**

1. Open a browser window.
    
2. Enter the Lernia base URL (e.g. _[https://lernia.com](https://lernia.com)_) into the address bar.
    
3. Press **Enter** to load the page.
    
4. After the initial render, inspect the visible UI components:
    
    - Header navigation
        
    - Marketing summary section
        
    - Buttons or links such as **“Sign Up”**, **“Log In”**, **“Explore Courses”**
        
5. Scroll down the page to reveal any additional public information sections.
    

---

## **Expected Results**

- **ER1:** The landing page loads without error (no HTTP 4xx or 5xx, no blank screen).
    
- **ER2:** The page displays the following public content:
    
    - High-level explanation of Lernia (mission / what the platform does).
        
    - Visible CTAs (Sign Up, Log In, Explore).
        
- **ER3:** The page **does NOT** display:
    
    - Personalized widgets
        
    - Favorites section
        
    - Profile shortcuts
        
    - Any data requiring authentication
        
- **ER4:** Navigation links that require authentication redirect to the login page if clicked.
    

---

## **Postconditions**

- PC1: User remains unauthenticated.
    
- PC2: No backend state or user information is modified.
    

---

## **BDD Scenario – ATC-04**

### Scenario: ATC-04 – View Landing Page (US04)

Given the user is not authenticated
  And the Lernia base URL is available
When the user opens the Lernia home page in the browser
Then the landing page loads successfully without errors
  And the page displays a platform summary explaining Lernia’s purpose
  And the page shows public CTAs such as "Sign Up", "Log In", and "Explore"
  And no authenticated-only elements (such as Favorites or Profile) are visible
  And the user remains unauthenticated

---

# **ATC-05 – Sign Up with valid data (US05 – happy path)**

### **User Story:** [US05 – Sign Up with valid data](#atc-05--sign-up-with-valid-data) – As a new visitor, I want to sign up so I can access Lerner features.

**Actor:** Unauthenticated user  
**Goal:** Successfully create a new user account.

---

## **Preconditions**

- P1: Email `ana.silva+new@lernia.com` does **not** exist in the system.
    
- P2: Registration endpoint is reachable and operational.
    
- P3: Password validation rules are clearly defined on frontend + backend.
    
- P4: Browser and device allow form submission and navigation.
    

---

## **Test Data**

- Name: **Ana Silva**
    
- Email: **ana.silva+new@lernia.com**
    
- Password: **ValidPass123!**
    

---

## **Steps**

1. From the landing page, click the **“Sign Up”** or **“Create Account”** button.
    
2. Wait for the registration page to load.
    
3. Fill the form fields:
    
    - **Name** → "Ana Silva"
        
    - **Email** → "ana.silva+new@lernia.com"
        
    - **Password** → "ValidPass123!"
        
4. Click the **“Register” / “Create account”** button.
    
5. Await server response.
    

---

## **Expected Results**

- **ER1:** No validation errors (all inputs pass frontend validations).
    
- **ER2:** Backend creates a **new user record** with the provided email.
    
- **ER3:** User receives one of the following:
    
    - Automatically authenticated → redirected to Explore/Profile
        
    - Redirected to Login with success message “Account created successfully”
        
- **ER4:** Repeating the same registration attempt triggers **duplicate email validation**, not a second account.
    

---

## **Postconditions**

- PC1: New account exists and is usable for login (see ATC-07).
    
- PC2: No duplicate accounts exist for same email.
    

---

## **BDD Scenario – ATC-05**

`Scenario: ATC-05 – Sign Up with valid data (US05 – happy path)   Given the user is not authenticated     And the email "ana.silva+new@lernia.com" is not registered in the system   When the user navigates to the Sign Up page     And the user enters valid registration data     And the user submits the registration form   Then the system creates a new user account     And no validation errors are shown     And the user is either automatically logged in or redirected to the Login page with a success message`

---

# **ATC-06 – Sign Up with existing email (US05 – error path)**

### **User Story:** [US05 – Sign Up with existing email](#atc-06--sign-up-with-existing-email) – prevent duplicate accounts.

**Actor:** Unauthenticated user  
**Goal:** Ensure duplicate registration is rejected.

---

## **Preconditions**

- P1: An account already exists with email `existing.user@lernia.com`.
    
- P2: Registration page loads normally.
    

---

## **Steps**

1. Navigate to **Sign Up** page.
    
2. Fill form with:
    
    - Name → any valid string
        
    - Email → `existing.user@lernia.com`
        
    - Password → any valid password
        
3. Click **“Register”**.
    

---

## **Expected Results**

- **ER1:** Registration is rejected.
    
- **ER2:** An error message is shown, e.g.:
    
    - “Email already registered”
        
- **ER3:** No new account is created (database count unchanged).
    

---

## **Postconditions**

- PC1: The existing account stays unchanged and valid.
    

---

## **BDD Scenario – ATC-06**

`Scenario: ATC-06 – Sign Up with existing email (US05 – error path)   Given an account already exists with email "existing.user@lernia.com"   When the user attempts to register using that same email   Then the system rejects the registration     And displays an error message indicating the email is already registered     And no new account is created`

---

# **ATC-07 – Sign In with valid credentials**

### **User Story:** [US06 – Sign In with valid credentials](#atc-07--sign-in-with-valid-credentials) – Log into Lernia.

**Actor:** Unauthenticated user

---

## **Preconditions**

- P1: An account exists with:
    
    - Email: `login.user@lernia.com`
        
    - Password: `ValidPass123!`
        
- P2: Login endpoint is reachable.
    

---

## **Steps**

1. Click **“Log In”** on landing page.
    
2. Enter credentials:
    
    - Email → `login.user@lernia.com`
        
    - Password → `ValidPass123!`
        
3. Click **“Login”**.
    

---

## **Expected Results**

- **ER1:** Frontend shows no validation errors.
    
- **ER2:** Backend authenticates successfully.
    
- **ER3:** Session/token is created.
    
- **ER4:** User is redirected to an authenticated page (Explore, Courses, or Profile).
    

---

## **Postconditions**

- User is authenticated and can visit protected routes.
    

---

## **BDD Scenario – ATC-07**

`Scenario: ATC-07 – Sign In with valid credentials (US06 – happy path)   Given an account exists with email "login.user@lernia.com" and password "ValidPass123!"   When the user enters these credentials on the Login page     And the user submits the form   Then authentication succeeds     And a session or token is created     And the user is redirected to an authenticated area of the application`

---

# **ATC-08 – Sign In with invalid password**

### **User Story:** [US06 – Sign In with invalid password](#atc-08--sign-in-with-invalid-password) – Prevent unauthorized access.

**Actor:** Unauthenticated user  
**Goal:** Verify invalid login is rejected.

---

## **Preconditions**

- P1: Same account as ATC-07 exists.
    

---

## **Steps**

1. Open **Login** page.
    
2. Fill form:
    
    - Email → `login.user@lernia.com`
        
    - Password → `WrongPass999`
        
3. Click **“Login”**.
    

---

## **Expected Results**

- **ER1:** Authentication fails.
    
- **ER2:** Error message displayed:
    
    - “Invalid credentials”
        
- **ER3:** No session token is created.
    
- **ER4:** Protected pages remain inaccessible.
    

---

## **Postconditions**

- User stays unauthenticated.
    
- Failed attempt may be logged.
    

---

## **BDD Scenario – ATC-08**

`Scenario: ATC-08 – Sign In with invalid password (US06 – error path)   Given an account exists with email "login.user@lernia.com"   When the user submits the password "WrongPass999" on the Login page   Then authentication fails     And an "Invalid credentials" error is shown     And no session is created     And the user remains unauthenticated`

---

# **ATC-09 – Recover Password (US07)**

### **User Story:** [US07 – Recover Password](#atc-09--recover-password) – As a user, I want to recover my password if I forget it.

**Actor:** Unauthenticated user

---

## **Preconditions**

- P1: Account exists with email `reset.user@lernia.com`.
    
- P2: Password recovery endpoint is configured.
    
- P3: Email delivery system is active.
    

---

## **Steps**

1. Open **Login** page.
    
2. Click **“Forgot password?”**.
    
3. Enter email `reset.user@lernia.com`.
    
4. Submit recovery request.
    

---

## **Expected Results**

- **ER1:** System verifies if email exists.
    
- **ER2:** Show a confirmation message:
    
    - “If this email exists, a reset link was sent.”
        
- **ER3:** A reset email is sent containing:
    
    - A secure, unique token
        
    - A URL to password reset page
        

---

## **Postconditions**

- User can follow reset link later to create new password.
    

---

## **BDD Scenario – ATC-09**

`Scenario: ATC-09 – Recover Password (US07)   Given an account exists with email "reset.user@lernia.com"     And the system has email delivery enabled   When the user submits a password reset request for that email   Then the system displays a confirmation message     And a reset email containing a secure link is sent to the user`

---

# **ATC-10 – Sign In using OAuth API (US08)**

### **User Story:** [US08 – Sign In using OAuth](#atc-10--sign-in-using-oauth) – As a user, I want to sign in using a third-party provider.

**Actor:** Unauthenticated user

---

## **Preconditions**

- P1: Lernia is configured with at least one OAuth provider (e.g. Google).
    
- P2: User has a valid Google account.
    
- P3: OAuth redirect URIs are correctly configured.
    

---

## **Steps**

1. Open **Login** page.
    
2. Click **“Continue with Google”**.
    
3. In the Google window, authenticate with valid credentials.
    
4. Accept permissions if requested.
    
5. Wait to be redirected back to Lernia.
    

---

## **Expected Results**

- **ER1:** OAuth flow completes with no errors.
    
- **ER2:** If first-time OAuth login:
    
    - Lernia creates a linked account **or** asks minimal onboarding questions.
        
- **ER3:** User becomes authenticated in Lernia.
    
- **ER4:** Next OAuth login should not require re-registration.
    

---

## **Postconditions**

- OAuth-linked Lernia account exists.
    

---

## **BDD Scenario – ATC-10**

`Scenario: ATC-10 – Sign In using OAuth API (US08)   Given the Lernia system is configured with Google OAuth     And the user has a valid Google account   When the user selects "Continue with Google" on the Login page     And completes OAuth authentication on the Google page   Then the OAuth flow completes successfully     And the user is redirected back to Lernia in an authenticated state     And if it is the first login, a linked Lernia account is created or onboarding is requested`

---

# 🔐 Authenticated User – Acceptance Tests

---

## **ATC-11 – View Profile (US09)**

### **User Story:** [US09 – View Profile](#atc-11--view-profile) – As an authenticated user, I want to view my profile so I can review my personal information.

**Actor:** Authenticated user  
**Goal:** See current personal information stored in the system.

---

### Preconditions

- P1: User has a valid Lernia account.
    
- P2: User is successfully authenticated (valid session / token).
    
- P3: User has at least:
    
    - Name
        
    - Email
        
    - Possibly location, age, or other optional fields stored in the profile.
        
- P4: Profile page route is accessible only for authenticated users.
    

---

### Steps

1. Log into Lernia as a valid user (if not already logged in).
    
2. From the main navigation, click the **“Profile”** or **user avatar**.
    
3. Wait for the **Profile** page to load.
    

---

### Expected Results

- **ER1:** The Profile page loads without errors (no 401/403/500).
    
- **ER2:** The page displays:
    
    - User’s full name.
        
    - Email address.
        
    - Any other stored attributes such as location, age, gender, etc.
        
- **ER3:** Data shown matches what is stored in the backend for that user.
    
- **ER4:** No other user’s data is visible (only the authenticated user's info).
    

---

### Postconditions

- PC1: No data is changed by just viewing the profile.
    
- PC2: User remains authenticated.
    

---

### BDD Scenario – ATC-11

`Scenario: ATC-11 – View Profile (US09)   Given a user is authenticated in Lernia     And the user has profile information stored in the system   When the user navigates to the Profile page   Then the Profile page loads successfully     And the user’s own name, email, and other profile fields are displayed     And no data belonging to other users is shown`

---

## **ATC-12 – Edit Profile (US10)**

### **User Story:** [US10 – Edit Profile](#atc-12--edit-profile) – As an authenticated user, I want to edit my profile so I can keep my information up to date.

**Actor:** Authenticated user  
**Goal:** Modify profile fields and see changes reflected.

---

### Preconditions

- P1: User is authenticated.
    
- P2: User profile already exists.
    
- P3: Profile page has an **Edit** mode / form.
    
- P4: Backend endpoint to update profile is available.
    

---

### Test Data (example)

- Old data:
    
    - Name: `Ana Silva`
        
    - Country: `Portugal`
        
- New data:
    
    - Name: `Ana Maria Silva`
        
    - Country: `Sweden`
        

---

### Steps

1. Log into Lernia and open the **Profile** page.
    
2. Click **“Edit Profile”**.
    
3. In the edit form:
    
    - Change **Name** to `Ana Maria Silva`.
        
    - Change **Country** (or location field) to `Sweden`.
        
4. Click **“Save”** or **“Update”**.
    
5. Wait for confirmation / page refresh.
    

---

### Expected Results

- **ER1:** Form validations run and accept the new values.
    
- **ER2:** Backend updates the profile record for this user.
    
- **ER3:** The Profile page shows updated values:
    
    - Name: `Ana Maria Silva`
        
    - Country: `Sweden`
        
- **ER4:** Refreshing the page (or re-login) still shows the updated information.
    

---

### Postconditions

- PC1: User’s profile is permanently updated.
    
- PC2: No other fields are unintentionally cleared or changed.
    

---

### BDD Scenario – ATC-12

`Scenario: ATC-12 – Edit Profile (US10)   Given the user is authenticated     And the user’s current name is "Ana Silva" and country is "Portugal"   When the user opens the Profile page     And the user enters "Ana Maria Silva" as the new name     And the user changes the country to "Sweden"     And the user saves the profile   Then the system persists the updated profile information     And the Profile page displays "Ana Maria Silva" and "Sweden"     And subsequent visits to the Profile page show the updated data`

---

## **ATC-13 – Log Out (US11)**

### **User Story:** [US11 – Log Out](#atc-13--log-out) – As an authenticated user, I want to log out so that I can end my session securely.

**Actor:** Authenticated user  
**Goal:** Terminate the session and prevent further access without login.

---

### Preconditions

- P1: User is authenticated.
    
- P2: A **Logout** button / option exists in the UI.
    

---

### Steps

1. While logged in, open any authenticated page (e.g. Explore or Profile).
    
2. Click the **“Log Out”** button in the header/menu/profile dropdown.
    
3. Wait for navigation / response.
    

---

### Expected Results

- **ER1:** Session / token is invalidated on frontend (cleared from local storage, cookies, etc.).
    
- **ER2:** Backend session (if any) is invalidated.
    
- **ER3:** User is redirected to:
    
    - Landing page, or
        
    - Login page.
        
- **ER4:** If the user tries to access a protected route again (e.g. `/profile`), they are redirected back to login.
    

---

### Postconditions

- PC1: User is no longer authenticated.
    
- PC2: Further protected operations require a new login.
    

---

### BDD Scenario – ATC-13

`Scenario: ATC-13 – Log Out (US11)   Given the user is authenticated in Lernia   When the user clicks the "Log Out" button   Then the system terminates the session or token     And the user is redirected to the public landing or login page     And any subsequent attempt to access protected pages requires authentication`

---

## **ATC-14 – Delete Account (US12)**

### **User Story:** [US12 – Delete Account](#atc-14--delete-account) – As an authenticated user, I want to delete my account so I can leave the platform and have my data removed or deactivated.

**Actor:** Authenticated user  
**Goal:** Permanently delete or deactivate account, depending on policy.

---

### Preconditions

- P1: User is authenticated.
    
- P2: There is a **Delete Account** option on profile / settings page.
    
- P3: The system has a clear policy (hard delete vs. soft delete).
    

---

### Steps

1. Log into Lernia and open **Profile** or **Account Settings** page.
    
2. Locate the **“Delete Account”** or **“Close account”** option.
    
3. Click **“Delete Account”**.
    
4. In the confirmation dialog, confirm the deletion (e.g. click **“Yes, delete my account”** or retype password if required).
    

---

### Expected Results

- **ER1:** The system confirms the deletion and removes/deactivates the user’s account according to policy.
    
- **ER2:** The current session is invalidated; user is immediately logged out.
    
- **ER3:** The user is redirected to a generic page (e.g. landing) with a message like “Your account has been deleted”.
    
- **ER4:** Subsequent attempts to log in with the same credentials fail (account no longer usable).
    

---

### Postconditions

- PC1: User account is deleted/deactivated.
    
- PC2: User cannot access any authenticated functionality anymore.
    

---

### BDD Scenario – ATC-14

`Scenario: ATC-14 – Delete Account (US12)   Given the user is authenticated   When the user navigates to the account settings     And the user requests account deletion     And the user confirms the deletion prompt   Then the system deletes or deactivates the user’s account according to policy     And the user is logged out     And future login attempts with the same credentials are rejected`

---

## **ATC-15 – View Course List (US13)**

### **User Story:** [US13 – View Courses Page](#atc-15--view-courses-page) – As an authenticated user, I want to view a list of courses so I can see what learning opportunities are available.

**Actor:** Authenticated user  
**Goal:** Access the paginated course catalogue.

---

### Preconditions

- P1: User is authenticated.
    
- P2: There are one or more courses stored in the database.
    
- P3: The route `/courses` (or equivalent) is protected but accessible to logged-in users.
    
- P4: Pagination is implemented on the course list.
    

---

### Steps

1. While logged in, open the main navigation menu.
    
2. Click **“Courses”** or equivalent menu option.
    
3. Wait for the **Course List** page to load.
    
4. Scroll through the list.
    
5. If pagination is present, navigate to the next page.
    

---

### Expected Results

- **ER1:** The Course List page loads without errors.
    
- **ER2:** A list of courses is displayed, each showing at least:
    
    - Course name
        
    - University or provider
        
    - Basic metadata (type, cost or duration, location/remote, language)
        
- **ER3:** Pagination controls (e.g. “Next”, page numbers) allow the user to see all courses if there are more than one page.
    
- **ER4:** The page is not accessible for unauthenticated users (they should be redirected to login).
    

---

### Postconditions

- PC1: No data is modified.
    
- PC2: User stays authenticated.
    

---

### BDD Scenario – ATC-15

`Scenario: ATC-15 – View Course List (US13)   Given the user is authenticated     And there are courses available in the system   When the user navigates to the Courses page   Then the system displays a paginated list of courses     And each course entry shows key information such as name and provider     And unauthenticated users cannot access this page`

---

## **ATC-16 – Search Course Name (US14)**

### **User Story:** [US13 – Search Courses by name](#atc-16--search-courses-by-name) – As an authenticated user, I want to search courses by name so I can quickly find relevant options.

**Actor:** Authenticated user  
**Goal:** Filter courses by a text search on the course name.

---

### Preconditions

- P1: User is authenticated.
    
- P2: Course List page is functional (see ATC-15).
    
- P3: There are courses with different names, for example:
    
    - `Software Engineering`
        
    - `Data Science Basics`
        
    - `Introduction to Design`
        

---

### Test Data

- Search text: `Software`
    

---

### Steps

1. Go to **Courses** page while logged in.
    
2. In the **Search by name** field, type `Software`.
    
3. Trigger the search either by:
    
    - Automatic update on typing, or
        
    - Clicking **“Apply Filters”** button if required.
        

---

### Expected Results

- **ER1:** The course list updates to show only courses whose names contain `Software` (case-insensitive).
    
- **ER2:** Courses that do not match the search text are not displayed.
    
- **ER3:** If no course matches, a clear **“No results found”** message is displayed instead of an empty blank area.
    

---

### Postconditions

- PC1: Filters remain applied until cleared or the user leaves the page.
    

---

### BDD Scenario – ATC-16

`Scenario: ATC-16 – Search Course Name (US14)   Given the user is authenticated     And the Courses page is open     And there are courses with different names in the system   When the user types "Software" in the course name search field     And the user applies the filter   Then the courses list is refreshed     And only courses whose name contains "Software" are displayed     And if no courses match, a "No results found" message is shown`

---

## **ATC-17 – Apply Filters To Course List (US15)**

### **User Story:** [US13 – Filter Courses](#atc-17--filter-courses) – As an authenticated user, I want to apply filters to the course list so I can narrow down options based on my criteria.

**Actor:** Authenticated user  
**Goal:** Filter courses by type, cost, duration, language, remote/onsite, etc.

---

### Preconditions

- P1: User is authenticated.
    
- P2: There are multiple courses with different attributes (type, language, cost, etc.).
    
- P3: Courses page has a **filter panel** with:
    
    - Course type (e.g. Bachelor, Master, Short Course)
        
    - Remote only toggle
        
    - Max cost
        
    - Duration
        
    - Languages
        
    - Countries
        
    - Areas of study
        

---

### Test Data (example)

- Filter:
    
    - Course Types: `MASTER`
        
    - Only remote: `true`
        
    - Max cost: `2000`
        
    - Duration: `24` months
        
    - Language: `English`
        
    - Country: `Sweden`
        

---

### Steps

1. Open **Courses** page.
    
2. Open the **Filters** panel.
    
3. Select:
    
    - Type: **MASTER**
        
    - Enable **Remote only**
        
    - Set **Max cost** to `2000`
        
    - Set **Duration** to `24` (months)
        
    - Select **English** in languages
        
    - Select **Sweden** in countries
        
4. Click **“Apply Filters”**.
    

---

### Expected Results

- **ER1:** Course list updates to show only the courses that match **all** selected filters.
    
- **ER2:** Each course displayed must satisfy:
    
    - Type = MASTER
        
    - Is Remote = true (or equivalent field)
        
    - Cost ≤ 2000
        
    - Duration ≤ or = 24 (depending on spec)
        
    - Language includes English
        
    - Country = Sweden
        
- **ER3:** If no course matches, a clear **“No courses match your criteria”** message is displayed.
    

---

### Postconditions

- PC1: Filter values remain visible/applied until cleared or user navigates away.
    

---

### BDD Scenario – ATC-17

`Scenario: ATC-17 – Apply Filters To Course List (US15)   Given the user is authenticated     And the Courses page is open     And multiple courses with different types, locations, costs, and languages exist   When the user selects course type "MASTER"     And the user enables the "Remote only" filter     And the user sets max cost to 2000     And the user sets duration to 24 months     And the user selects language "English" and country "Sweden"     And the user applies the filters   Then the courses list only displays courses that satisfy all selected criteria     And if no courses satisfy the filters, a "No courses match your criteria" message is shown`

---

## **ATC-18 – View University List (US16)**

### **User Story:** [US14 – View Universities Page](#atc-18--view-universities-page) – As an authenticated user, I want to view a list of universities so that I can explore where courses are offered.

**Actor:** Authenticated user  
**Goal:** Access paginated list of universities.

---

### Preconditions

- P1: User is authenticated.
    
- P2: University list endpoint is populated (one or more universities exist).
    
- P3: Route `/universities` (or equivalent) is implemented.
    

---

### Steps

1. From the main navigation (while logged in), click **“Universities”**.
    
2. Wait for the **University List** page to load.
    
3. Scroll through the list.
    
4. If pagination exists, go to page 2.
    

---

### Expected Results

- **ER1:** University list page loads successfully.
    
- **ER2:** Each university entry shows:
    
    - University name
        
    - Country and city
        
    - Possibly a short description or type.
        
- **ER3:** If there are more than one page, pagination works properly.
    

---

### Postconditions

- PC1: No data changes occur.
    

---

### BDD Scenario – ATC-18

`Scenario: ATC-18 – View University List (US16)   Given the user is authenticated     And there are universities stored in the system   When the user navigates to the Universities page   Then the system displays a paginated list of universities     And each university entry shows its name and location at minimum`

---

## **ATC-19 – Search University Name (US17)**

**User Story:**  
US17 – As an authenticated user, I want to search universities by name so I can quickly find specific institutions.

**Actor:** Authenticated user

---

### Preconditions

- P1: User is authenticated.
    
- P2: There are multiple universities, e.g.:
    
    - `University of Porto`
        
    - `Lund University`
        
    - `Stockholm University`
        

---

### Test Data

- Search text: `Lund`
    

---

### Steps

1. Go to **Universities** page.
    
2. Locate the **University search** text input.
    
3. Type `Lund` in the search field.
    
4. If required, click **“Apply Filters”** or wait for auto-update.
    

---

### Expected Results

- **ER1:** University list updates to only show entries whose name contains `Lund`.
    
- **ER2:** Universities with names not matching the term are not shown.
    
- **ER3:** If no match is found, show a user-friendly **“No universities found”** message.
    

---

### Postconditions

- PC1: Search filter remains active until cleared.
    

---

### BDD Scenario – ATC-19

`Scenario: ATC-19 – Search University Name (US17)   Given the user is authenticated     And the Universities page is open     And there are universities with different names in the system   When the user types "Lund" into the university search field     And the search is applied   Then only universities whose name contains "Lund" are displayed     And if there are no matches, a "No universities found" message is shown`

---

## **ATC-20 – Apply Filters To University List (US18)**

**User Story:**  
US18 – As an authenticated user, I want to apply filters to the university list so I can find institutions matching my preferences (country, area, etc.).

**Actor:** Authenticated user

---

### Preconditions

- P1: User is authenticated.
    
- P2: University list has several entries with different:
    
    - Countries
        
    - Cities
        
    - Possibly areas of study or tags.
        
- P3: The **Universities** page includes a filter panel (e.g. country, area, cost of living, etc.).
    

---

### Test Data (example)

- Filter:
    
    - Country: `Sweden`
        
    - Area of study: `Computer Science`
        

---

### Steps

1. Navigate to **Universities** page.
    
2. Open the **Filter** panel (if collapsed).
    
3. Set **Country** to `Sweden`.
    
4. Select **Area of Study** = `Computer Science` (if available).
    
5. Click **“Apply Filters”**.
    

---

### Expected Results

- **ER1:** University list updates to show only universities located in `Sweden` (and optionally offering CS if modelled that way).
    
- **ER2:** Universities not matching the filters disappear from the list.
    
- **ER3:** If no universities match the selected filters, the system shows a clear feedback message (e.g. “No universities match your criteria”).
    

---

### Postconditions

- PC1: Filters remain active until the user resets or leaves the page.
    

---

### BDD Scenario – ATC-20

Scenario: ATC-20 – Apply Filters To University List (US18)   

Given the user is authenticated     
And the Universities page is open     
And universities from multiple countries and areas of study exist   

When the user selects country "Sweden"     
And the user selects area of study "Computer Science"     
And the user applies the filters   

Then the universities list only displays universities in Sweden that match the selected criteria     
And if no universities match, a "No universities match your criteria" message is shown

---

# **ATC-21 — View Scholarships Page (US15)**

**User Story:**  
US15 – As an authenticated user, I want to view a list of scholarships so I can understand financial support opportunities.

**Actor:** Authenticated user  
**Goal:** Access a paginated list of scholarships.

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: Scholarship list exists with at least one scholarship.
    
- P3: `/scholarships` route (or similar) is implemented and protected.
    

---

### **Steps**

1. Log into Lernia.
    
2. Click **“Scholarships”** on the main menu.
    
3. Wait for the Scholarship List page to load.
    
4. Scroll through the list.
    
5. Navigate pages (if pagination exists).
    

---

### **Expected Results**

- ER1: Scholarship list loads successfully (200 OK).
    
- ER2: Each entry shows key information such as:
    
    - Scholarship name
        
    - Sponsor/university
        
    - Basic description
        
    - Deadline and eligibility summary
        
- ER3: Pagination works correctly.
    
- ER4: If user is not authenticated, access should be denied/redirected.
    

---

### **Postconditions**

- PC1: No data changes occur.
    

---

### **BDD Scenario – ATC-21**

`Scenario: ATC-21 – View Scholarships Page (US15)   Given the user is authenticated     And scholarships exist in the system   When the user navigates to the Scholarships page   Then the system displays a paginated list of scholarships     And each scholarship entry shows its name and key eligibility information`

---

---

# **ATC-22 — Search Scholarships (US15)**

**User Story:**  
US15 – As an authenticated user, I want to search scholarships by name so I can quickly find relevant financial aid.

**Actor:** Authenticated user  
**Goal:** Filter scholarships by name.

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: Scholarships exist with names such as:
    
    - “Erasmus Mobility Grant”
        
    - “Merit Excellence Scholarship”
        
    - “Women in STEM Scholarship”
        

---

### **Test Data**

- Search text: `Erasmus`
    

---

### **Steps**

1. Open the **Scholarships** page.
    
2. Locate the **search field**.
    
3. Type `Erasmus`.
    
4. Apply the filter (or let auto-search run).
    

---

### **Expected Results**

- ER1: List updates to show only scholarships whose name contains `Erasmus`.
    
- ER2: Non-matching scholarships disappear from list.
    
- ER3: If zero results, display **“No scholarships found”** message.
    

---

### **Postconditions**

- PC1: Search filter stays active until cleared.
    

---

### **BDD Scenario – ATC-22**

`Scenario: ATC-22 – Search Scholarships (US15)   Given the user is authenticated     And multiple scholarships exist with different names   When the user types "Erasmus" in the scholarship search field     And the search is applied   Then only scholarships whose name contains "Erasmus" are displayed     And if none match, a "No scholarships found" message is shown`

---

---

# **ATC-23 — Filter Scholarships (US15)**

**User Story:**  
US15 – As an authenticated user, I want to apply filters to the scholarships list so I can find opportunities matching my criteria.

**Actor:** Authenticated user  
**Goal:** Filter scholarships by eligibility, country, area, etc.

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: Scholarships exist with varying:
    
    - Countries
        
    - Areas of study
        
    - Award amounts
        
    - Deadlines
        
- P3: Filter panel exists on the scholarships page.
    

---

### **Test Data (example)**

Filters:

- Country = `Sweden`
    
- Area of study = `Engineering`
    
- Max award amount = `3000 €`
    

---

### **Steps**

1. Open **Scholarships** page.
    
2. Expand the filter panel.
    
3. Select:
    
    - Country: Sweden
        
    - Area: Engineering
        
    - Max award: 3000
        
4. Click **Apply Filters**.
    

---

### **Expected Results**

- ER1: Results update to only include scholarships matching **all** filters.
    
- ER2: Non-matching entries disappear.
    
- ER3: If no matches, system shows **“No scholarships match your criteria”**.
    

---

### **Postconditions**

- PC1: Filters remain until removed.
    

---

### **BDD Scenario – ATC-23**

`Scenario: ATC-23 – Filter Scholarships (US15)   Given the user is authenticated     And scholarships exist with different eligibility, countries, and award amounts   When the user applies filters for country "Sweden"     And the user selects area "Engineering"     And the user sets max award to 3000   Then only scholarships that match all selected criteria are displayed     And if none match, the system shows "No scholarships match your criteria"`

---

---

# **ATC-24 — View Course Details (US16)**

**User Story:**  
US16 – As an authenticated user, I want to view full course details so I can decide whether the course interests me.

**Actor:** Authenticated user

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: A list of courses exists (see ATC-15).
    
- P3: Each course has a details page with:
    
    - Name, description
        
    - University
        
    - Duration, cost, language
        
    - Curriculum
        
    - Application deadlines
        

---

### **Steps**

1. Go to **Courses** page.
    
2. Click on a specific course card (e.g., “Software Engineering Master”).
    

---

### **Expected Results**

- ER1: Detailed Course page opens.
    
- ER2: Page displays full information:
    
    - Course title
        
    - Full description
        
    - University details
        
    - Start date, application deadline
        
    - Duration, credits, cost
        
    - Curriculum or modules
        
- ER3: Page loads without errors.
    

---

### **Postconditions**

- PC1: No data is changed.
    

---

### **BDD Scenario – ATC-24**

`Scenario: ATC-24 – View Course Details (US16)   Given the user is authenticated     And a course with detailed information exists   When the user clicks on that course in the Courses list   Then the Course Details page is displayed     And the page shows the course name, description, university, cost, duration, and curriculum`

---

---

# **ATC-25 — View University Details (US17)**

**User Story:**  
US17 – As an authenticated user, I want to view details about a university to understand its programs, location, and reputation.

**Actor:** Authenticated user

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: University list exists (ATC-18).
    
- P3: University details page contains:
    
    - Name
        
    - Location
        
    - Description
        
    - Programs, facilities, contact info
        
    - Reviews section
        

---

### **Steps**

1. Navigate to **Universities** page.
    
2. Click a specific university (e.g., “University of Porto”).
    

---

### **Expected Results**

- ER1: University details page opens.
    
- ER2: Page displays:
    
    - University name
        
    - City, country
        
    - Overview text
        
    - List of programs or areas
        
    - Facilities and contact info
        
- ER3: Reviews section appears (if implemented).
    

---

### **Postconditions**

- PC1: Nothing changes on backend.
    

---

### **BDD Scenario – ATC-25**

`Scenario: ATC-25 – View University Details (US17)   Given the user is authenticated     And universities exist in the system   When the user clicks on a university in the list   Then the University Details page is shown     And the page displays the university name, location, description, and programs`

---

---

# **ATC-26 — View Scholarship Details (US18)**

**User Story:**  
US18 – As an authenticated user, I want to view full scholarship details so I can assess eligibility and deadlines.

**Actor:** Authenticated user

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: Scholarships list exists (ATC-21).
    
- P3: Each scholarship has detailed fields such as:
    
    - Eligibility
        
    - Award amount
        
    - Deadlines
        
    - Application requirements
        

---

### **Steps**

1. Navigate to the Scholarships List.
    
2. Click on a specific scholarship.
    

---

### **Expected Results**

- ER1: Scholarship details page opens.
    
- ER2: It shows:
    
    - Title
        
    - Eligibility requirements
        
    - Award/Aid amount
        
    - Deadlines
        
    - Application instructions
        
- ER3: Layout loads correctly.
    

---

### **Postconditions**

- PC1: No data changes.
    

---

### **BDD Scenario – ATC-26**

`Scenario: ATC-26 – View Scholarship Details (US18)   Given the user is authenticated     And scholarships with detailed information exist   When the user selects a scholarship from the list   Then the Scholarship Details page is displayed     And the page shows eligibility, deadlines, award amount, and application steps`

---

---

# **ATC-27 — View Reviews on Universities (US19)**

**User Story:**  
US19 – As an authenticated user, I want to view reviews for a university so I can understand others’ experiences.

**Actor:** Authenticated user

---

### **Preconditions**

- P1: User is authenticated.
    
- P2: University details include reviews.
    
- P3: Reviews already exist for at least one university.
    

---

### **Steps**

1. Navigate to **Universities** page.
    
2. Click on any university that has reviews.
    
3. Scroll to the **Reviews** section.
    

---

### **Expected Results**

- ER1: Reviews section loads.
    
- ER2: Each review shows:
    
    - Reviewer name (or anonymised identifier)
        
    - Rating (stars)
        
    - Review text
        
    - Date of review
        
- ER3: Reviews correspond **only** to the selected university.
    
- ER4: If no reviews, message “No reviews yet” is shown.
    

---

### **Postconditions**

- PC1: No backend changes occur.
    

---

### **BDD Scenario – ATC-27**

`Scenario: ATC-27 – View Reviews on Universities (US19)   Given the user is authenticated     And at least one university has reviews in the system   When the user opens the details page of that university     And scrolls to the Reviews section   Then the system displays all reviews associated with that university     And each review shows rating, text, author, and date`

---

# **ATC-28 — Add Review to a University (US19)**

**User Story:**  
US19 – As an authenticated user, I want to submit a review for a university so others can benefit from my experience.

**Actor:** Authenticated user  
**Goal:** Submit a written review + star rating for a selected university.

---

## **Preconditions**

- P1: User is authenticated.
    
- P2: University exists and is visible in the university list.
    
- P3: The university's detail page has a **“Reviews”** section with:
    
    - Review text box
        
    - Star rating selector
        
    - “Post Review” button
        

---

## **Test Data (example)**

- Review text: `"Great facilities, very supportive professors!"`
    
- Rating: `5 stars`
    

---

## **Steps**

1. Log into Lernia.
    
2. Navigate to **Universities** page.
    
3. Select a university (e.g., “University of Porto”).
    
4. Scroll to the **Reviews** section.
    
5. Enter the review text: `"Great facilities..."`
    
6. Select **5 stars**.
    
7. Click **“Post Review”**.
    

---

## **Expected Results**

- ER1: Review submission is accepted (no validation errors).
    
- ER2: The review appears **immediately** in the review list.
    
- ER3: Displayed review shows:
    
    - User’s name (or anonymised ID)
        
    - Rating (stars)
        
    - Review text
        
    - Creation date
        
- ER4: Backend successfully stores the review under that university.
    
- ER5: If the review fails submission, an error message appears.
    

---

## **Postconditions**

- PC1: New review stored in the system.
    
- PC2: Review is visible to all authenticated users.
    

---

## **BDD Scenario – ATC-28**

`Scenario: ATC-28 – Add Review to a University (US19)   Given the user is authenticated     And the university details page shows a Reviews section   When the user writes a review and selects a star rating     And clicks the "Post Review" button   Then the system stores the review     And the review appears immediately in the list with author, rating, text, and date`

---

# **ATC-29 — View Favorites Section in User Profile (US20)**

**User Story:**  
US20 – As an authenticated user, I want to view my list of favorite courses so I can easily revisit them.

**Actor:** Authenticated user  
**Goal:** Display all courses added to favorites inside the profile page.

---

## **Preconditions**

- P1: User is authenticated.
    
- P2: User already has **at least one course** marked as favorite.
    
- P3: Profile page contains a **Favorites section**.
    
- P4: Favorites are ordered by **most recently added first**.
    

---

## **Steps**

1. Log into Lernia.
    
2. Navigate to the **Profile** page.
    
3. Scroll to the **Favorites** section.
    

---

## **Expected Results**

- ER1: Favorites section loads with no errors.
    
- ER2: Each favorite course is displayed with:
    
    - Course title
        
    - University name
        
    - Thumbnail or short description
        
- ER3: Favorites appear in **descending chronological order**.
    
- ER4: If user has no favorites, system shows message:
    
    - “You have no saved courses yet.”
        

---

## **Postconditions**

- PC1: Profile data remains unchanged.
    
- PC2: Favorites list is ready for interactions (open course, remove, etc.).
    

---

## **BDD Scenario – ATC-29**

`Scenario: ATC-29 – View Favorites in Profile (US20)   Given the user is authenticated     And the user has at least one favorite course saved   When the user navigates to their Profile page     And scrolls to the Favorites section   Then the system displays all favorite courses     And the courses are ordered with the most recently added first`

---

# **ATC-30 — Add Course to Favorites (US20)**

**User Story:**  
US20 – As an authenticated user, I want to add a course to favorites so I can find it later easily.

**Actor:** Authenticated user  
**Goal:** Mark a course as a favorite.

---

## **Preconditions**

- P1: User is authenticated.
    
- P2: User is on a course detail page (e.g., “Data Science MSc”).
    
- P3: Course supports the **favorites** feature.
    
- P4: The course has a **heart/like** button in its UI:
    
    - Outlined heart = not in favorites
        
    - Filled red heart = added to favorites
        

---

## **Steps**

1. Log into Lernia.
    
2. Open any course page from the Courses list.
    
3. Locate the **outlined heart icon**.
    
4. Click the heart icon.
    

---

## **Expected Results**

- ER1: The outlined heart icon becomes **filled red** instantly.
    
- ER2: A success message may appear:
    
    - “Course added to your favorites.”
        
- ER3: Course is added to the user’s favorites in the backend.
    
- ER4: Returning to the profile favorites section shows the newly added course in **first position**.
    
- ER5: Clicking again should remove it (toggle behaviour), but toggling is tested separately.
    

---

## **Postconditions**

- PC1: The course is now stored in the user’s favorites list.
    

---

## **BDD Scenario – ATC-30**

`Scenario: ATC-30 – Add Course to Favorites (US20)   Given the user is authenticated     And the user is viewing a course details page   When the user clicks the outlined heart icon   Then the icon becomes filled     And the course is added to the user's favorites list     And the course appears first in the Favorites section of the Profile page`

---

# 👤 Admin Acceptance Tests

## ATC-31 – Manage Users (ADM01)

**User Story:**  
ADM01 – As an Admin, I want to manage users (list, search, block/unblock, delete) so I can ensure safe and correct platform usage.

**Actor:** Admin  
**Goal:** View and manage the list of users (status, basic info, actions).

---

### Preconditions

- P1: An **Admin** account exists and is authenticated.
    
- P2: There is at least one **regular user** in the system.
    
- P3: Admin has access to an **“Admin / Users Management”** page or section containing:
    
    - Users table or list
        
    - Search/filter inputs (e.g. by name, email, role, status)
        
    - Actions like **Block / Unblock** and **Delete user**
        

---

### Steps

1. Log into Lernia as an **Admin**.
    
2. Navigate to the **Admin → Users Management** page.
    
3. Observe the list of users displayed.
    
4. Use the search bar to search for a specific user by email or name (e.g. `student.demo@lernia.com`).
    
5. Select a user and click **“Block”**.
    
6. Confirm the block action in the confirmation dialog.
    
7. Refresh or revisit the users page.
    
8. Select the same user and click **“Unblock”**.
    
9. Confirm the unblock action.
    
10. Optionally, select a test user and click **“Delete”**, then confirm.
    

---

### Expected Results

- ER1: Users list loads with:
    
    - Name
        
    - Email
        
    - Role (e.g. USER, ADMIN)
        
    - Status (e.g. ACTIVE, BLOCKED)
        
- ER2: Search filters the list correctly by the given criteria.
    
- ER3: After clicking **“Block”**:
    
    - The user’s status changes to **BLOCKED**.
        
    - Blocked user can no longer log in (if they try).
        
- ER4: After clicking **“Unblock”**:
    
    - Status returns to **ACTIVE**.
        
    - User can log in again.
        
- ER5: After deleting a test user:
    
    - That user no longer appears in the users list.
        
    - Further attempts to log in with that user fail.
        

---

### Postconditions

- PC1: User records reflect any performed actions (blocked, unblocked, deleted).
    
- PC2: Admin audit logs (if implemented) obtain entries for each action.
    

---

### BDD Scenario – ATC-31

`Scenario: ATC-31 – Admin manages users (ADM01)   Given an admin is authenticated     And there are existing user accounts in the system   When the admin searches for a specific user     And blocks that user   Then the user status becomes BLOCKED     And the user can no longer log in    When the admin unblocks the same user   Then the user status becomes ACTIVE again    When the admin deletes a test user   Then that user no longer appears in the users list     And that user cannot authenticate anymore`

---

## ATC-32 – Reset User Password (ADM02)

**User Story:**  
ADM02 – As an Admin, I want to reset a user’s password so I can help them regain access if they are unable to log in.

**Actor:** Admin  
**Goal:** Trigger a password reset or directly set a temporary password for a user.

---

### Preconditions

- P1: Admin is authenticated.
    
- P2: At least one user account exists with a valid email.
    
- P3: Admin UI provides:
    
    - A way to locate a specific user
        
    - An action **“Reset password”** (or equivalent)
        
- P4: Email sending is configured, or password reset token mechanism exists.
    

---

### Test Data (example)

- Target user email: `forgot.user@lernia.com`
    

---

### Steps

1. Log into Lernia as **Admin**.
    
2. Navigate to **Admin → Users Management**.
    
3. Search for `forgot.user@lernia.com`.
    
4. Click on **“Reset password”** / **“Send reset link”** for that user.
    
5. Confirm the reset action.
    
6. Check the expected behaviour:
    
    - EITHER:
        
        - User receives email with reset link (if testing with real email/dev mailbox),
            
    - OR:
        
        - A temporary password is generated and shown to the admin.
            

---

### Expected Results

- ER1: System accepts the reset request without errors.
    
- ER2: A reset token OR new temporary password is generated.
    
- ER3: If email-based:
    
    - A reset email is sent to `forgot.user@lernia.com` containing a secure link.
        
- ER4: If temp password-based:
    
    - Admin sees a temporary password in the UI with a message like  
        “Share this temporary password with the user so they can log in and update their password.”
        
- ER5: Old password is invalidated after reset (user must use the new link/temp password).
    

---

### Postconditions

- PC1: User’s credential state is updated to reflect reset.
    
- PC2: User can regain access by following the reset flow.
    

---

### BDD Scenario – ATC-32

`Scenario: ATC-32 – Admin resets a user's password (ADM02)   Given an admin is authenticated     And a user with email "forgot.user@lernia.com" exists   When the admin triggers a "Reset password" action for that user   Then the system generates a reset token or temporary password     And a reset email is sent or a temporary password is shown to the admin     And the user's old password can no longer be used to log in`

---

## ATC-33 – Manage Universities (ADM03)

**User Story:**  
ADM03 – As an Admin, I want to manage universities (create, update, deactivate) so I can keep the information accurate and up to date.

**Actor:** Admin  
**Goal:** Create, edit and deactivate universities visible in search and filters.

---

### Preconditions

- P1: Admin is authenticated.
    
- P2: Admin has access to **Admin → Universities Management**.
    
- P3: Universities table/page shows:
    
    - Name
        
    - Country / City
        
    - Status (ACTIVE / INACTIVE)
        
    - Actions (Edit, Deactivate, Create New)
        

---

### Steps

1. Log in as Admin.
    
2. Navigate to **Admin → Universities**.
    
3. Click **“Create new university”**.
    
4. Fill in fields:
    
    - Name: `Test International University`
        
    - City: `Test City`
        
    - Country: `Testland`
        
    - Description: `Demo university for testing.`
        
5. Save the new university.
    
6. Return to the list and search for `Test International University`.
    
7. Open it in **Edit** mode and update the description.
    
8. Save changes.
    
9. Click **“Deactivate”** (or “Archive”) for that university.
    
10. Try to find it from the public **Universities** page (user side).
    

---

### Expected Results

- ER1: New university is created and visible in the Admin list.
    
- ER2: Editing updates the fields correctly:
    
    - Updated description appears in admin and public view.
        
- ER3: After deactivation:
    
    - Status in admin list becomes **INACTIVE**.
        
    - University no longer appears in public filters/search results for regular users.
        
- ER4: If reactivation is supported and used (optional):
    
    - University becomes visible again to users.
        

---

### Postconditions

- PC1: Test university exists in the database, possibly in INACTIVE state after the scenario.
    
- PC2: Public pages respect the ACTIVE/INACTIVE status.
    

---

### BDD Scenario – ATC-33

`Scenario: ATC-33 – Admin manages universities (ADM03)   Given an admin is authenticated     And the admin is on the Universities Management page   When the admin creates a new university with valid data   Then the new university appears in the admin universities list    When the admin edits that university's details   Then the updated data is visible in both admin and public views    When the admin deactivates that university   Then the university status becomes INACTIVE     And the university no longer appears in public university searches`

---

## ATC-34 – Manage Courses (ADM04)

**User Story:**  
ADM04 – As an Admin, I want to manage courses (create, update, configure filters and metadata) so that the catalogue remains correct and searchable.

**Actor:** Admin  
**Goal:** Create, edit and manage course metadata linked to universities.

---

### Preconditions

- P1: Admin is authenticated.
    
- P2: At least one **university** already exists to attach courses to.
    
- P3: Admin can access **Admin → Courses Management**.
    
- P4: UI supports:
    
    - Creating a course
        
    - Editing course details
        
    - Defining attributes like cost, duration, language, course type, remote/presential
        

---

### Test Data (example)

- Course name: `MSc in Applied Data Science`
    
- University: `Test International University`
    
- Type: `MASTER`
    
- Cost: `8000`
    
- Duration: `24 months`
    
- Language: `English`
    
- Remote: `true`
    

---

### Steps

1. Log in as Admin.
    
2. Go to **Admin → Courses**.
    
3. Click **“Create new course”**.
    
4. Fill all mandatory fields with the test data above.
    
5. Select `Test International University` as the associated university.
    
6. Save the course.
    
7. Search for `MSc in Applied Data Science` in the admin courses list.
    
8. Open the course and update:
    
    - Cost to `9000`
        
    - Duration to `18 months`
        
9. Save changes.
    
10. As a regular authenticated user (or using another browser), go to **Courses** page and search for that course by name and filters (e.g. language = English, type = Master).
    

---

### Expected Results

- ER1: New course appears in the admin list and is correctly linked to the specified university.
    
- ER2: Edited fields (cost, duration) are updated and reflected in:
    
    - Admin view
        
    - Public **Courses** page and filters
        
- ER3: Course is searchable by:
    
    - Name
        
    - Type (Master)
        
    - Language (English)
        
    - University
        
- ER4: If a course is “deactivated” or “hidden” (optional action) it should:
    
    - Remain visible in Admin
        
    - Disappear from public catalogue.
        

---

### Postconditions

- PC1: Course is persisted and linked to a valid university.
    
- PC2: Any changes influence the behaviour of user-side filters and details.
    

---

### BDD Scenario – ATC-34

`Scenario: ATC-34 – Admin manages courses (ADM04)   Given an admin is authenticated     And at least one university exists   When the admin creates a new course with valid data   Then the course appears in the admin course list     And it is associated with the selected university    When the admin updates the course cost and duration   Then the new values are visible in the course details     And the course can be found using the appropriate filters in the public Courses page`

---

## ATC-35 – Manage Scholarships (ADM05)

**User Story:**  
ADM05 – As an Admin, I want to manage scholarships so I can help users find financial support opportunities.

**Actor:** Admin  
**Goal:** Create, edit and manage scholarships, including eligibility and deadlines.

---

### Preconditions

- P1: Admin is authenticated.
    
- P2: Admin can access **Admin → Scholarships Management**.
    
- P3: Scholarships entity has fields such as:
    
    - Name
        
    - Sponsor / Provider
        
    - Eligible countries/programmes
        
    - Amount / type
        
    - Application deadline
        
    - Link or contact
        

---

### Test Data (example)

- Name: `Global STEM Excellence Scholarship`
    
- Provider: `Lernia Foundation`
    
- Eligible countries: `Portugal, Spain, Sweden`
    
- Amount: `Full tuition`
    
- Deadline: `2026-01-31`
    

---

### Steps

1. Log in as Admin.
    
2. Navigate to **Admin → Scholarships**.
    
3. Click **“Create new scholarship”**.
    
4. Fill in the fields using the test data above.
    
5. Save the scholarship.
    
6. Search for `Global STEM Excellence Scholarship` in the admin scholarships list.
    
7. Open the scholarship and modify the deadline to `2026-03-31`.
    
8. Save the changes.
    
9. As an authenticated user, open **Scholarships** page and search/filter to find this record.
    

---

### Expected Results

- ER1: New scholarship appears in the admin list after creation.
    
- ER2: Edited fields (deadline etc.) are updated and shown correctly in:
    
    - Admin details
        
    - Public scholarship details page
        
- ER3: The new scholarship is:
    
    - Visible in the scholarships listing
        
    - Filterable by criteria like country, study area, and deadlines (as implemented).
        
- ER4: If scholarship is deactivated/archived:
    
    - It must not appear in the public list but remains visible to Admin.
        

---

### Postconditions

- PC1: Scholarship data is stored and used in the search and filter logic for users.
    
- PC2: Admin can maintain an up-to-date catalogue of opportunities.
    

---

### BDD Scenario – ATC-35

`Scenario: ATC-35 – Admin manages scholarships (ADM05)   Given an admin is authenticated     And the admin is on the Scholarships Management page   When the admin creates a new scholarship with valid data   Then the scholarship appears in the admin scholarships list    When the admin updates the scholarship deadline   Then the new deadline is visible in the scholarship details     And the scholarship can be found in the public Scholarships page using the appropriate filters`

---

## ATC-36 – View Analytics Dashboard (ADM06*)

**User Story:**  
ADM06 – As an Admin, I want to view an analytics dashboard so I can monitor platform usage and key KPIs (users, favorites, reviews, etc.).

**Actor:** Admin  
**Goal:** Get an overview of platform metrics via a dashboard.

---

### Preconditions

- P1: Admin is authenticated.
    
- P2: Analytics Dashboard feature is implemented and reachable via **Admin → Analytics** or similar.
    
- P3: The system has at least some usage data:
    
    - Registered users
        
    - Courses and universities
        
    - Some favorites, reviews, or logins
        

---

### Steps

1. Log in as Admin.
    
2. Navigate to **Admin → Analytics**.
    
3. Wait for the dashboard to load.
    
4. Observe the key metrics widgets, such as:
    
    - Total number of registered users.
        
    - Number of active users (recent logins).
        
    - Number of courses, universities, scholarships.
        
    - Number of reviews and favorites.
        
5. Interact with filters if available:
    
    - Change date range (e.g. last 7 days, last 30 days).
        
    - Filter by country or study area if supported.
        

---

### Expected Results

- ER1: Analytics dashboard loads without errors.
    
- ER2: Default view shows aggregated statistics (e.g. totals) for the whole system.
    
- ER3: Changing any filter (date range, category) updates charts and numbers accordingly.
    
- ER4: Data is internally consistent:
    
    - Total users in analytics matches the count in the Users Management page.
        
    - Course counts match those in Courses Management.
        
- ER5: If no data exists for some metric, dashboard displays:
    
    - Zero values or “No data” messages instead of errors.
        

---

### Postconditions

- PC1: No data is modified by simply viewing analytics.
    
- PC2: Admin gains a clear and reliable overview of platform usage.
    

---

### BDD Scenario – ATC-36

`Scenario: ATC-36 – Admin views analytics dashboard (ADM06)   Given an admin is authenticated     And there is existing usage data in the system   When the admin opens the Analytics Dashboard page   Then the dashboard displays key metrics such as total users, courses, and scholarships    When the admin changes the date range or other filters   Then the charts and KPIs update accordingly     And the values are consistent with the underlying data in the system`

---

## 💎 Premium User Acceptance Tests

### ATC-37 – Access Premium Features (PREM01)

**User Story:**  
PREM01 – As a **Premium user**, I want to access premium-only features so that I can get extra value (advanced filters, personalised recommendations, priority support, etc.).

**Actor:** Premium user  
**Goal:** Confirm that premium features are available only to users with an active premium subscription.

---

#### Preconditions

- P1: A **premium subscription** model is active in the platform.
    
- P2: A test user exists with:
    
    - Account: `premium.user@lernia.com`
        
    - Role/flag: `isPremium = true` or `plan = PREMIUM`
        
- P3: There are **visible premium features**, for example:
    
    - Advanced course filters (e.g. “only top-ranked universities”, “ROI ranking”, “scholarship match”)
        
    - Personalized recommendations section (“Recommended for you”)
        
    - Priority support chat or a “Premium Support” contact option
        
- P4: There is at least one **non-premium** user to contrast behaviour (e.g. `basic.user@lernia.com`).
    

---

#### Steps

1. Log out of any existing session.
    
2. Log in as the **premium user**:
    
    - Email: `premium.user@lernia.com`
        
    - Password: valid premium password.
        
3. Navigate to the main **Explore/Courses** page.
    
4. Locate the **premium-only elements**, for example:
    
    - “Advanced filters” section.
        
    - Badge or label indicating “Premium”.
        
5. Use at least one premium feature, for example:
    
    - Apply an advanced filter like “Scholarships matched to my profile”.
        
    - View a personalised recommendation list.
        
6. Navigate to another premium area, such as:
    
    - “Premium Dashboard”
        
    - “Premium Support”
        
7. Log out.
    
8. Log in as a **non-premium** user: `basic.user@lernia.com`.
    
9. Navigate to the same areas (Explore/Courses, support).
    
10. Check whether the premium features are:
    
    - Hidden, or
        
    - Disabled with an “Upgrade to Premium” message.
        

---

#### Expected Results

- ER1: When logged in as **premium user**:
    
    - Premium UI elements are **visible** (e.g., advanced filters, badges, premium sections).
        
- ER2: Using premium functionality:
    
    - Works without error.
        
    - Returns valid results (e.g. refined course listings, personalised recommendations).
        
- ER3: When logged in as **non-premium user**:
    
    - Premium-only features are **not directly usable**:
        
        - Either not visible at all, **or**
            
        - Shown but disabled, with an “Upgrade” CTA.
            
- ER4: Access control is enforced on the backend:
    
    - If a non-premium user attempts to call a premium-only API, the response is an error (e.g. 403 Forbidden or equivalent business error).
        

---

#### Postconditions

- PC1: The premium user’s subscription status remains unchanged (still premium).
    
- PC2: No data is corrupted; only feature access is checked.
    
- PC3: The behaviour clearly differentiates **premium vs non-premium** experience.
    

---

#### BDD Scenario – ATC-37

`Scenario: ATC-37 – Premium user accesses premium-only features (PREM01)   Given a user with an active premium subscription exists     And the user is authenticated as "premium.user@lernia.com"   When the user navigates to the Courses or Explore page   Then premium-only UI elements such as advanced filters or recommendations are visible     And the user can use these premium features successfully    When the user logs out     And logs in as a non-premium user "basic.user@lernia.com"     And navigates to the same pages   Then premium-only features are not usable     And the user either does not see them or sees an "Upgrade to Premium" prompt`

---

### ATC-38 – Cancel Premium Subscription (PREM02)

**User Story:**  
PREM02 – As a **Premium user**, I want to cancel my premium subscription so that I can go back to the free plan without unexpected charges.

**Actor:** Premium user  
**Goal:** Allow a premium user to cancel their subscription and revert to the standard experience, while keeping their account.

---

#### Preconditions

- P1: A **premium user** exists and is currently on an active subscription:
    
    - User: `premium.user@lernia.com`
        
    - Status: `isPremium = true`, or `plan = PREMIUM`, with valid billing state.
        
- P2: There is a **“Billing / Subscription / Account”** page reachable from profile or settings.
    
- P3: That page has a visible option:
    
    - **“Cancel Premium”** / **“Downgrade to Free”** / **“End subscription”**
        
- P4: The backend supports:
    
    - Marking the subscription as cancelled.
        
    - Optionally scheduling the cancellation at end of billing period.
        

---

#### Steps

1. Log in as **premium.user@lernia.com**.
    
2. Navigate to **Profile → Account / Subscription / Billing**.
    
3. Confirm that the current plan is shown as **“Premium”** (or equivalent).
    
4. Click on **“Cancel Premium”** / **“Manage subscription”**.
    
5. If a confirmation dialog or extra step appears:
    
    - Read the message about consequences (loss of premium features, date of effect).
        
    - Confirm cancellation.
        
6. Observe the subscription status update on the same page:
    
    - Immediately downgraded to “Free”, **or**
        
    - Marked as “Scheduled to cancel at [date]”.
        
7. Log out.
    
8. Log in again as the same user.
    
9. Navigate to pages where premium features existed:
    
    - Explore/Courses advanced filters.
        
    - Premium dashboard or premium support.
        
10. Check whether premium features are still accessible.
    

---

#### Expected Results

- ER1: Before cancellation:
    
    - Subscription section clearly indicates **Premium** status.
        
- ER2: After confirming cancellation:
    
    - The system updates the plan to:
        
        - Either **FREE/Standard** immediately, or
            
        - “Premium until [end date], cancellation scheduled”.
            
- ER3: Premium-only features behave according to current status:
    
    - If cancellation is immediate:
        
        - Premium features are no longer available.
            
        - “Upgrade to Premium” messages appear where relevant.
            
    - If cancellation is scheduled:
        
        - Premium remains active until the given date.
            
- ER4: No account deletion occurs:
    
    - User can still log in as a free user.
        
- ER5: Billing/invoices (if integrated) reflect the non-renewal of Premium.
    

---

#### Postconditions

- PC1: User remains a valid **non-premium** account after cancellation (once effective).
    
- PC2: Subscription renewal is disabled.
    
- PC3: Access control aligns with the new plan:
    
    - No backend API for premium features can be used by this user once premium is inactive.
        

---

#### BDD Scenario – ATC-38

`Scenario: ATC-38 – Premium user cancels premium subscription (PREM02)   Given a user "premium.user@lernia.com" has an active premium subscription     And the user is authenticated   When the user navigates to the Subscription or Billing page     And clicks on "Cancel Premium"     And confirms the cancellation   Then the user's subscription status is updated to either Free or "cancellation scheduled"     And future renewals are disabled    When the user logs in again after the cancellation is effective     And navigates to pages with premium-only features   Then the user can no longer access premium features     And sees the standard free user experience with the option to upgrade again`

---



