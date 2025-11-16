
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
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/1](https://github.com/MESW-LES-2025/H/issues/1) & [https://github.com/MESW-LES-2025/H/issues/22](https://github.com/MESW-LES-2025/H/issues/22)  
**Mockup:** _Figma — Register Page_  

<img width="358" height="253" alt="image" src="https://github.com/user-attachments/assets/191c714b-6355-4c5f-9d72-62986425b4a2" />

**Acceptance Tests:** ATC-01, ATC-02  
**Assigned To:** Ana Carolina Coutinho ([acarolinacc](https://github.com/acarolinacc)) & Maria Vieira ([mariajvieira](https://github.com/mariajvieira))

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

- [x] Implement backend `/register` endpoint

- [x] Validate username, email and password

- [x] Connect Angular form to backend

- [ ] Add frontend validation + error messages

- [x] Write acceptance tests

- [ ] Write backend unit tests

## **US-02 — Sign In**

**Priority:** High  
**Description:** As a user, I want to enter my account so I can access my preferences.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/3](https://github.com/MESW-LES-2025/H/issues/3) & [https://github.com/MESW-LES-2025/H/issues/23](https://github.com/MESW-LES-2025/H/issues/23) 
**Mockup:** _Figma — Login Page_  

<img width="358" height="253" alt="image" src="https://github.com/user-attachments/assets/070b5003-18ca-41c1-bee6-43e2b5aa652e" />

**Acceptance Tests:** ATC-03, ATC-04  
**Assigned To:** Ana Carolina Coutinho ([acarolinacc](https://github.com/acarolinacc)) & Maria Vieira ([mariajvieira](https://github.com/mariajvieira))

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

- [x] Implement backend `/login` 

- [x] Validate credentials

- [ ] UI error handling

- [ ] Add backend unit tests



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

- [ ] Backend: generate reset token

- [ ] Implement email sending

- [ ] Create password reset frontend

- [ ] Connect frontend to backend

- [ ] Add acceptance test


## **US-04 — Filter by Cost of Living**

**Priority:** High  
**Description:** As a user, I want to filter the courses by cost of living so that I can choose options that fit my budget.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/25](https://github.com/MESW-LES-2025/H/issues/25) & [https://github.com/MESW-LES-2025/H/issues/51](https://github.com/MESW-LES-2025/H/issues/51) &[https://github.com/MESW-LES-2025/H/issues/50](https://github.com/MESW-LES-2025/H/issues/50)  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/25](https://github.com/MESW-LES-2025/H/issues/25)
**Acceptance Tests:** ATC-24  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the course search page  
  When I select a cost-of-living range  
  Then only courses matching that range appear.


### **Tasks**

- [ ] Add cost-of-living attribute to course

- [ ] Backend filtering logic

- [ ] Frontend filter UI

- [ ] Acceptance test


## **US-05 — Filter by Country**

**Priority:** High  
**Description:** As a user, I want to filter the courses by country so I can view the ones I am interested in.
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/26](https://github.com/MESW-LES-2025/H/issues/26) & [https://github.com/MESW-LES-2025/H/issues/53](https://github.com/MESW-LES-2025/H/issues/53) & [https://github.com/MESW-LES-2025/H/issues/54](https://github.com/MESW-LES-2025/H/issues/54)
**Acceptance Tests:** ATC-25  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the courses page  
  When I choose a country from the filter  
  Then only courses from that country appear.


### **Tasks**

- [ ] Country field in course model

- [ ] Backend: country filter logic

- [ ] Frontend dropdown

- [ ] Acceptance test


## **US-06 — Filter by Mobility (Public Transport)**

**Priority:** Medium  
**Description:** As a user, I want to filter universities by mobility/public transport so I can find accessible ones.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/27](https://github.com/MESW-LES-2025/H/issues/27)
**Acceptance Tests:** ATC-11  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am filtering universities  
  When I enable the “Public Transport” filter  
  Then only universities with mobility support appear.


### **Tasks**

- [ ] Add mobility metadata to university

- [ ] Backend filtering logic

- [ ] Frontend toggle button

- [ ] Acceptance test


## **US-07 — Filter by Language**

**Priority:** High  
**Description:** As a user, I want to filter universities by teaching language so I can study in a comfortable language.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/28](https://github.com/MESW-LES-2025/H/issues/28) & [https://github.com/MESW-LES-2025/H/issues/54](https://github.com/MESW-LES-2025/H/issues/54) & [https://github.com/MESW-LES-2025/H/issues/55](https://github.com/MESW-LES-2025/H/issues/55)
**Acceptance Tests:** ATC-12  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on the search page  
  When I select a language  
  Then only universities teaching in that language appear.


### **Tasks**

- [ ] Add language attribute to DB

- [ ] Implement backend filter

- [ ] UI dropdown for languages

- [ ] Acceptance test


## **US-08 — View Scholarships**

**Priority:** High  
**Description:** As a user, I want to see available scholarships so I can plan financially.  
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/29](https://github.com/MESW-LES-2025/H/issues/29) & [https://github.com/MESW-LES-2025/H/issues/59](https://github.com/MESW-LES-2025/H/issues/59) & [https://github.com/MESW-LES-2025/H/issues/58](https://github.com/MESW-LES-2025/H/issues/58)
**Acceptance Tests:** ATC-16  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on a university page  
  When I open the scholarships section  
  Then the available scholarships are shown.


### **Tasks**

- [ ] Scholarship model

- [ ] Backend endpoint

- [ ] UI section for displaying scholarships

- [ ] Acceptance test



## **US-09 — Search by Name**

**Priority:** High  
**Description:** As a user, I want to search universities by name so I can quickly find what I’m looking for. 
**Issue Link:** [https://github.com/MESW-LES-2025/H/issues/30](https://github.com/MESW-LES-2025/H/issues/30) & [https://github.com/MESW-LES-2025/H/issues/57](https://github.com/MESW-LES-2025/H/issues/57) & [https://github.com/MESW-LES-2025/H/issues/56](https://github.com/MESW-LES-2025/H/issues/56) 
**Acceptance Tests:** ATC-09  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I type a university name  
  When I press search  
  Then matching universities appear.


### **Tasks**

- [ ] Search bar UI

- [ ] Backend name-based query

- [ ] Acceptance test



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

- [x] University detail page

- [ ] Backend: getUniversity endpoint

- [x] UI sections: info, contacts, facilities, courses

- [ ] Acceptance tests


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

- [x] Course page UI

- [ ] Backend: getCourse endpoint

- [ ] Populate all course metadata

- [ ] Acceptance tests


## **US-12 — View Course List (Per University)**

**Priority:** High  
**Description:** As a user, I want to see the list of available courses for each university so that I can easily explore all study options within that institution.  
**Issue Link:** [#4 – FRONTEND: University Page](https://github.com/MESW-LES-2025/H/issues/4)  
**Mockup:** _Figma – University Page (Courses section)_  
**Acceptance Tests:** ATC-17  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am on a university page  
  When I scroll to the courses section  
  Then all available courses are displayed.
- **AC2 — Navigation to course details**  
  Given I am viewing the course list for a university  
  When I click on a specific course  
  Then I am redirected to that course’s detail page.



### **Tasks**

- [x] UI display course list component

- [ ] Backend: listCoursesByUniversity

- [ ] Acceptance test


## **US-13 — View Admission Requirements**

**Priority:** High
**Description:** As a user, I want to see the admission requirements of a course so that I can understand whether I am eligible to apply.  
**Issue Link:** [#1 – View Course Page / Backend Course Info](https://github.com/MESW-LES-2025/H/issues/1)    
**Acceptance Tests:** ATC-27  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1**  
  Given I am viewing a course  
  When I open the admission requirements section  
  Then the required academic criteria appear.


### **Tasks**

- [ ] Requirements UI

- [ ] Backend: requirements field

- [ ] Acceptance test

---
# Logged User Stories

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

- [x] Implement backend `/register` endpoint

- [x] Validate username, email and password

- [x] Connect Angular form to backend

- [ ] Add frontend validation + error messages

- [ ] Write acceptance tests

- [ ] Write backend unit tests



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

- [x] Implement backend `/login` 

- [x] Validate credentials

- [ ] UI error handling

- [ ] Add backend unit tests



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

- [ ] Backend: generate reset token

- [ ] Implement email sending

- [ ] Create password reset frontend

- [ ] Connect frontend to backend

- [ ] Add acceptance test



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

- [ ] Add cost-of-living attribute to course

- [ ] Backend filtering logic

- [ ] Frontend filter UI

- [ ] Acceptance test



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

- [ ] Country field in course model

- [ ] Backend: country filter logic

- [ ] Frontend dropdown

- [ ] Acceptance test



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

- [ ] Add mobility metadata to university

- [ ] Backend filtering logic

- [ ] Frontend toggle button

- [ ] Acceptance test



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

- [ ] Add language attribute to DB

- [ ] Implement backend filter

- [ ] UI dropdown for languages

- [ ] Acceptance test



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

- [ ] Scholarship model

- [ ] Backend endpoint

- [ ] UI section for displaying scholarships

- [ ] Acceptance test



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

- [ ] Search bar UI

- [ ] Backend name-based query

- [ ] Acceptance test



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

- [ ] University detail page

- [ ] Backend: getUniversity endpoint

- [ ] UI sections: info, contacts, facilities, courses

- [ ] Acceptance tests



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

- [ ] Course page UI

- [ ] Backend: getCourse endpoint

- [ ] Populate all course metadata

- [ ] Acceptance tests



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

- [ ] Display course list component

- [ ] Backend: listCoursesByUniversity

- [ ] Acceptance test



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

- [ ] Requirements UI

- [ ] Backend: requirements field

- [ ] Acceptance test

---

# **Administrator Stories**

## **US-23 — Manage University Data**

**Priority:** High  
**Description:** As an administrator, I want to add or edit university information so that the data on the platform stays accurate and up to date.  
**Issue Link:** _(TBD — Admin dashboard issue)_  
**Mockup:** _(Figma — Admin Dashboard)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** ATC-34

### **Acceptance Criteria**

- **AC1 — Add University Information**  
  Given I am logged in as an administrator  
  When I open the “Add University” form and submit valid data  
  Then a new university entry is created and becomes visible in the catalogue.

- **AC2 — Edit University Information**  
  Given I am an administrator viewing a university’s admin panel  
  When I update its fields and save  
  Then the university’s information is updated everywhere in the platform.

- **AC3 — Validation Errors**  
  Given I submit invalid data  
  When I attempt to save  
  Then I see validation error messages and the update is not applied.


### **Tasks**

- [ ] Admin dashboard: create/edit university form

- [ ] Backend: `POST /admin/university` (create)

- [ ] Backend: `PUT /admin/university/{id}` (update)

- [ ] Validate fields: name, location, languages, facilities, contacts

- [ ] Refresh UI after save

- [ ] Acceptance test cases

- [ ] Unit tests for admin operations



## **US-24 — Manage Course Data**

**Priority:** High  
**Description:** As an administrator, I want to add or edit course information so the catalogue remains accurate and useful.  
**Issue Link:** _(TBD — Admin course management)_  
**Mockup:** _(Figma — Admin “Course Management”)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** ATC-35

### **Acceptance Criteria**

- **AC1 — Add Course**  
  Given I am logged in as admin  
  When I fill and submit the “Add Course” form  
  Then the course is added to the selected university.

- **AC2 — Edit Course Data**  
  Given a course exists  
  When I modify fields (duration, tuition fees, requirements…)  
  Then the updated information appears correctly on the public course page.

- **AC3 — Data Integrity**  
  Given I attempt to save incomplete data  
  When I submit the form  
  Then validation errors are shown and the course is not updated.


### **Tasks**

- [ ] Admin course form UI

- [ ] Backend: `POST /admin/course`

- [ ] Backend: `PUT /admin/course/{id}`

- [ ] Link course to university model

- [ ] Acceptance test

- [ ] Unit tests for CRUD operations



## **US-25 — Moderate Reviews**

**Priority:** High  
**Description:** As an administrator, I want to moderate and remove inappropriate reviews so that the community remains respectful and trustworthy.  
**Issue Link:** _(TBD — Review moderation)_  
**Mockup:** _(Figma — Moderation Panel)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** ATC-36

### **Acceptance Criteria**

- **AC1 — View Reviews Pending Moderation**  
  Given I am logged in as an admin  
  When I access the moderation panel  
  Then I can see all reviews flagged or pending validation.

- **AC2 — Remove Review**  
  Given I view a review that violates rules  
  When I click “Remove Review”  
  Then the review is deleted and no longer visible to users.

- **AC3 — Approve Review**  
  Given a review is flagged but acceptable  
  When I click “Approve”  
  Then the review becomes publicly visible again.


### **Tasks**

- [ ] Admin moderation panel UI

- [ ] Backend: `GET /admin/reviews/pending`

- [ ] Backend: `DELETE /admin/review/{id}`

- [ ] Backend: approve endpoint

- [ ] Acceptance test

- [ ] Unit tests for moderation logic



## **US-26 — Manage User Accounts** 

**Priority:** Medium  
**Description:** As an administrator, I want to manage user accounts so that the platform maintains integrity and security.  
**Mockup:** _(Figma — Admin User Management)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** _(Not in original ATCs — recommended to add)_

### **Acceptance Criteria**

- **AC1 — View Users**  
  Given I am logged in as admin  
  When I access the user management tab  
  Then I see all registered users and their roles.

- **AC2 — Disable a User**  
  Given a user violates rules  
  When I click “Disable”  
  Then the account becomes inactive and cannot log in.


### **Tasks**

- [ ] User management table UI

- [ ] Backend: list users

- [ ] Backend: disable account

- [ ] Audit logging

- [ ] Unit tests



## **US-27 — Manage Taxonomies (Areas, Countries, Languages, Sectors)** 

**Priority:** Medium  
**Description:** As an administrator, I want to add or edit taxonomies used across the platform to keep data structured.  
**Mockup:** _(Figma — Admin Taxonomy Config)_  
**Assigned To:** _TBD_

### **Acceptance Criteria**

- **AC1 — Add Taxonomy Item**  
  Given I am in the taxonomy management area  
  When I add a new item (e.g., language or study area)  
  Then the new option becomes available platform-wide.

- **AC2 — Edit Taxonomy Item**  
  Given an existing taxonomy value  
  When I modify it  
  Then the update propagates safely to all dependent data.


### **Tasks**

- [ ] Taxonomy management UI

- [ ] Backend: CRUD for taxonomies

- [ ] Update dropdowns on frontend

- [ ] Unit tests

---

# **Premium User Stories**

## **US-28 — Access Predictive Analytics**

**Priority:** Low  
**Description:** As a premium user, I want to access predictive analytics (e.g., chances of admission or profile compatibility) so that I can make better-informed decisions.  
**Issue Link:** _(TBD — Premium analytics module)_  
**Mockup:** _(Figma — Premium Dashboard)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** _(Recommended but not originally defined)_

### **Acceptance Criteria**

- **AC1 — View Predictive Analytics**  
  Given I am logged in with a premium account  
  When I access the analytics dashboard  
  Then I can see predictive metrics about admission likelihood, course fit, or mobility recommendations.

- **AC2 — Permission Enforcement**  
  Given I am logged in with a standard (non-premium) account  
  When I attempt to access premium analytics  
  Then I am shown an upgrade screen instead of the analytics.


### **Tasks**

- [ ] Create analytics dashboard UI

- [ ] Backend endpoint: `/premium/analytics`

- [ ] Connect model with recommendation or scoring logic

- [ ] Premium access guard (frontend + backend)

- [ ] Acceptance test for premium access restriction

- [ ] Unit test for scoring logic



## **US-29 — Receive Personalized Course Suggestions**

**Priority:** Medium  
**Description:** As a premium user, I want to receive personalized course suggestions based on my profile and activity so that I can quickly discover best-fit opportunities.  
**Issue Link:** _(TBD — Recommendation Engine)_  
**Mockup:** _(Figma — Suggestions Page)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** _(Recommended: ATC-Premium-Suggestions)_

### **Acceptance Criteria**

- **AC1 — Personalized Suggestions**  
  Given I am logged in as a premium user  
  When I navigate to the suggestions page  
  Then I see a list of recommended courses tailored to my preferences, interests, and saved favorites.

- **AC2 — Recommendation Updating**  
  Given my preferences or browsing behavior change  
  When I refresh the suggestions page  
  Then the recommendations adapt accordingly.

- **AC3 — Permission Enforcement**  
  Given I am not a premium user  
  When I try to access the suggestions page  
  Then I see an upgrade prompt.


### **Tasks**

- [ ] Build “Suggestions” UI page

- [ ] Backend recommender API

- [ ] Data inputs: favorites, searches, filters, profile

- [ ] Access control (premium only)

- [ ] Acceptance tests (positive + negative)

- [ ] Unit tests for recommendation algorithm



## **US-30 — Cancel Subscription**

**Priority:** Medium  
**Description:** As a premium user, I want to cancel my subscription so that I don’t pay for a service I no longer want.  
**Issue Link:** _(TBD — Subscription Management)_  
**Mockup:** _(Figma — Subscription Settings)_  
**Assigned To:** _TBD_  
**Acceptance Tests:** _(Recommended: ATC-Premium-Cancel)_

### **Acceptance Criteria**

- **AC1 — Successful Cancellation**  
  Given I am a premium user  
  When I navigate to subscription settings and click “Cancel Subscription”  
  Then my subscription is terminated and my account returns to standard privileges.

- **AC2 — Legal & Data Requirements**  
  Given cancellation occurs  
  When the system adjusts my privileges  
  Then premium-only data remains available but premium features become inaccessible.

- **AC3 — Confirmation Step**  
  Given I click “Cancel Subscription”  
  When the confirmation modal appears  
  Then I must confirm before cancellation takes effect.


### **Tasks**

- [ ] Subscription settings UI

- [ ] Backend endpoint: `DELETE /premium/subscription`

- [ ] Update user role to non-premium

- [ ] Premium access guard deactivation

- [ ] Acceptance test for role change

- [ ] Unit test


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
