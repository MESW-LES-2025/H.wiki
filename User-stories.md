
# **1. Actors**

| Identifier               | Description                                                                                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **User**                 | A generic entity that represents any person interacting with the system.                                                                                        |
| **Unauthenticated User** | Can browse universities and courses, view details and filters. Cannot save favorites or interact beyond viewing. Must register or log in for extended features. |
| **Authenticated User**   | Logged in via email or OAuth. Can save favorites, manage lists, compare courses, and interact with personalised content.                                        |
| **Administrator**        | Manages data quality, creates or edits institutions/courses, handles moderation and validates imported data.                                                    |
| **OAuth API**            | External authentication provider used for safe login and registration.                                                                                          |

---

# **Project's user stories**

# General User Stories

## **US-01 — Account Creation**

**Priority:** High  
**Description:** As a user, I want to create an account so that I can have access to my preferences.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/1](https://github.com/MESW-LES-2025/H/issues/1)  
**Mockup:** _(Figma — Register Page)_  
**Acceptance Tests:** ATC-01, ATC-02  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1 — Successful Registration**  
  Given I am on the registration page  
  When I enter valid information and click “Register”  
  Then my account is created and I am redirected to my preferences.


- **AC2 — Failed Registration**  
  Given I am on the registration page  
  When I submit invalid or incomplete data  
  Then an error message appears and the account is not created.


### **Tasks**

-  Implement backend `/register` endpoint

-  Validate username, email and password

-  Encrypt password using BCrypt

-  Connect Angular form to backend

-  Add frontend validation + error messages

-  Write acceptance tests

-  Write backend unit tests

## **US-02 — Sign In**

**Priority:** High  
**Description:** As a user, I want to enter my account so I can access my preferences.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/3](https://github.com/MESW-LES-2025/H/issues/3)  
**Mockup:** _(Figma — Login Page)_  
**Acceptance Tests:** ATC-03, ATC-04  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1 — Successful Login**  
  Given I am on the login page  
  When I enter valid credentials  
  Then I am logged in and redirected to my homepage.


- **AC2 — Failed Login**  
  Given I am on the login page  
  When I enter invalid credentials  
  Then an error message is shown.


### **Tasks**

-  Implement backend `/login` with JWT

-  Validate credentials

-  Store JWT on frontend (secure storage)

-  UI error handling

-  Add tests (positive + negative)

-  Add backend unit tests



## **US-03 — Password Recovery**

**Priority:** High  
**Description:** As a user, I want to recover my account if I forget my password so that I don’t lose access.  
**Mockup:** _(Figma — Recovery Page)_  
**Acceptance Tests:** ATC-05  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1 — Email Sent**  
  Given I am on the login page  
  When I click “Forgot Password” and submit my email  
  Then a recovery email is sent to my inbox.


### **Tasks**

-  Backend: generate reset token

-  Implement email sending

-  Create password reset frontend

-  Connect frontend to backend

-  Add acceptance test


## **US-04 — Filter by Cost of Living**

**Priority:** High  
**Description:** As a user, I want to filter the courses by cost of living so that I can choose options that fit my budget.  
**Acceptance Tests:** ATC-24  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the course search page  
  When I select a cost-of-living range  
  Then only courses matching that range appear.


### **Tasks**

-  Add cost-of-living attribute to course

-  Backend filtering logic

-  Frontend filter UI

-  Acceptance test


## **US-05 — Filter by Country**

**Priority:** High  
**Description:** As a user, I want to filter the courses by country so I can view the ones I am interested in.  
**Acceptance Tests:** ATC-25  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the courses page  
  When I choose a country from the filter  
  Then only courses from that country appear.


### **Tasks**

-  Country field in course model

-  Backend: country filter logic

-  Frontend dropdown

-  Acceptance test


## **US-06 — Filter by Mobility (Public Transport)**

**Priority:** Medium  
**Description:** As a user, I want to filter universities by mobility/public transport so I can find accessible ones.  
**Acceptance Tests:** ATC-11  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am filtering universities  
  When I enable the “Public Transport” filter  
  Then only universities with mobility support appear.


### **Tasks**

-  Add mobility metadata to university

-  Backend filtering logic

-  Frontend toggle button

-  Acceptance test


## **US-07 — Filter by Language**

**Priority:** High  
**Description:** As a user, I want to filter universities by teaching language so I can study in a comfortable language.  
**Acceptance Tests:** ATC-12  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the search page  
  When I select a language  
  Then only universities teaching in that language appear.


### **Tasks**

-  Add language attribute to DB

-  Implement backend filter

-  UI dropdown for languages

-  Acceptance test


## **US-08 — View Scholarships**

**Priority:** High  
**Description:** As a user, I want to see available scholarships so I can plan financially.  
**Acceptance Tests:** ATC-16  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on a university page  
  When I open the scholarships section  
  Then the available scholarships are shown.


### **Tasks**

-  Scholarship model

-  Backend endpoint

-  UI section for displaying scholarships

-  Acceptance test



## **US-09 — Search by Name**

**Priority:** High  
**Description:** As a user, I want to search universities by name so I can quickly find what I’m looking for.  
**Acceptance Tests:** ATC-09  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I type a university name  
  When I press search  
  Then matching universities appear.


### **Tasks**

-  Search bar UI

-  Backend name-based query

-  Acceptance test



## **US-10 — View University Page**

**Priority:** High  
**Description:** As a user, I want to view university details such as contacts, offer, facilities and more.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/4](https://github.com/MESW-LES-2025/H/issues/4)  
**Acceptance Tests:** ATC-13, ATC-14, ATC-15, ATC-17  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I click a university  
  When the page loads  
  Then I see details, contacts, facilities and course list.


### **Tasks**

-  University detail page

-  Backend: getUniversity endpoint

-  UI sections: info, contacts, facilities, courses

-  Acceptance tests


## **US-11 — View Course Page**

**Priority:** High  
**Description:** As a user, I want to see details of a course such as syllabus, fees, requirements and schedule.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/1](https://github.com/MESW-LES-2025/H/issues/1)  
**Acceptance Tests:** ATC-26, ATC-27, ATC-28, ATC-29, ATC-30  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on a course page  
  When the page loads  
  Then I see duration, fees, requirements, start dates and career prospects.


### **Tasks**

-  Course page UI

-  Backend: getCourse endpoint

-  Populate all course metadata

-  Acceptance tests


## **US-12 — View Course List (Per University)**

**Priority:** High  
**Acceptance Tests:** ATC-17  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on a university page  
  When I scroll to the courses section  
  Then all available courses are displayed.


### **Tasks**

-  Display course list component

-  Backend: listCoursesByUniversity

-  Acceptance test


## **US-13 — View Admission Requirements**

**Priority:** High  
**Acceptance Tests:** ATC-27  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am viewing a course  
  When I open the admission requirements section  
  Then the required academic criteria appear.


### **Tasks**

-  Requirements UI

-  Backend: requirements field

-  Acceptance test

---

| Title | Priority | Description | Issue Link |
|-------|----------|-------------| --------- |
| Account Creation | High | As a user, I want to create an account so that I can have access to my preferences | [url](https://github.com/MESW-LES-2025/H/issues/1) |
| Sign in | High | As a user, I want to enter my account so that I can have access to my preferences |[url](https://github.com/MESW-LES-2025/H/issues/3)|
| Password Recovery | High | As a user, I want to recover my account if I forget my password so that I don't lose access | |
| Filter by Cost of Living | High | As a user, I want to filter the courses by cost of living so that I can filter which results fit my budget | |
| Filter by Country | High | As a user, I want to filter the courses by country so that I can see the countries I am interested in | |
| Filter by Mobility | Medium | As a user, I want to filter the universities by availability of public transport so that I can see the universities I can commute easily to | |
| Filter by Language | High | As a user, I want to filter universities by language of instruction so that I can study in a language I am comfortable with | |
| View Scholarships | High | As a user, I want to see available scholarships for each university so that I can plan financially | |
| Search by Name | High | As a user, I want to search universities by name so that I can quickly find the one I am looking for | |
| View University Page | High | As a user, I want to view the university page so that I can see what is the academic offer, the contact info and more information|[url](https://github.com/MESW-LES-2025/H/issues/4)|
| View Course Page | High | As a user, I want to view the course page so that I can see what the syllabus, admission requirements and other information | [url](https://github.com/MESW-LES-2025/H/issues/1) |
| View Course List | High | As a user, I want to see the list of available courses for each university so that I can explore my study options | [url](https://github.com/MESW-LES-2025/H/issues/4)|
| View Admission Requirements | High | As a user, I want to see admission requirements for each course so that I can understand eligibility criteria | [url](https://github.com/MESW-LES-2025/H/issues/1) |

### Logged User Stories

| Title | Priority | Description | Issue Link |
|-------|----------|-------------| ---------- |
| View Profile | High | As a logged user, I want to view my profile so that I have access to my data and my preferences | [url](https://github.com/MESW-LES-2025/H/issues/2)|
| Write University Review | Medium | As a logged user, I want to review my university so that other students can have honest opinions about it | |
| Read Student Reviews | High | As a logged user, I want to see reviews by another students so that I can have honest opinions about the universities | |
| Manage Reviews | Medium | As a logged user, I want to edit or delete my reviews so that I can update my opinion if necessary | |
| Save Favorite Universities | Medium | As a logged user, I want to save my favorite universities so that I have direct access to them | |
| Manage Favorites List | Medium | As a logged user, I want to manage my list of favorite universities so that I can add or remove them anytime | |
| Change Password | High | As a logged user, I want to change my password so that my account remains secure | |
| Profile Editing | High | As a logged user, I want to edit my profile so that I keep my personal information updated | |
| Account Deletion| High | As a logged user, I want to delete my account so I can remove my personal data and stop using the service | |

## Administrator Stories

| Title | Priority | Description | Issue Link |
|-------|----------|-------------| ---------- |
| Manage University Data | High | As an administrator, I want to add or edit university information so that the data on the platform stays accurate and up to date | |
| Moderate Reviews | High | As an administrator, I want to moderate reviews and remove inappropriate content so that the community maintains a respectful environment | |

### Premium User Stories

| Title | Priority | Description | Issue Link |
|-------|----------|-------------|------------ |
| Access Predictive Analytics | Low | As a premium user, I want to access predictive analytics (e.g., chances of admission) so that I can make better-informed decisions | |
| Receive Personalized Suggestions | Medium | As a premium user, I want to receive personalized course suggestions based on my profile and previous activity ||
| Cancel Subscription| Medium | As a premium user, I want to cancel my subscription so that I don't pay for a service I don't use anymore | |
