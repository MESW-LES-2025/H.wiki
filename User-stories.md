
## **1. Actors**

| Identifier | Description |
| ---------- | ----------- |
| **User**                 | A generic entity that represents any person interacting with the system. |
| **Unauthenticated User** | Can browse universities and courses, view details and filters. Cannot save favorites or interact beyond viewing. Must register or log in for extended features. |
| **Authenticated User**   | Logged in via email or OAuth. Can save favorites, manage lists, compare courses, and interact with personalised content. |
| **Premium User**         | Authenticated user who pays for enhanced access; receives premium features such as exclusive content, additional filtering options, priority support, or other advanced capabilities (specifics to be defined). |
| **Administrator**        | Manages data quality, creates or edits institutions/courses, handles moderation and validates imported data. |
| **OAuth API**            | External authentication provider used for safe login and registration. |

---

## 2. User Stories

### 2.1. User

| Identifier | Name | Priority | Description | Size | Issue Link | Acceptance Test | Mockup |
|------------|------|----------|-------------|------|------------|--|--|
| US01 | View About Us Page | Medium | As a User, I want to view the about page, so that I can learn about the creators of the website. | 1 |[Issue #102](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?filterQuery=&pane=issue&itemId=142036887&issue=MESW-LES-2025%7CH%7C102)||[About Us Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#47-about-us-page)|
| US02 | Consult FAQs | Medium | As a User, I want to consult the FAQs section, so that I can find answers to my doubts. | 2 |[Issue #129](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=iterations%3A%40current&pane=issue&itemId=143292101&issue=MESW-LES-2025%7CH%7C129)|||

### 2.2. Unauthenticated User

| Identifier | Name | Priority | Description | Size | Issue Link |Acceptance Test | Mockup |
|------------|------|----------|-------------|------|------------|--|--|
| US04 | View Landing Page | High | As a Guest, I want to access the landing page, so that I can explore the website before deciding to sign up. | 2 | [Issue #101](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?filterQuery=&pane=issue&itemId=142033939&issue=MESW-LES-2025%7CH%7C101)||[Home Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#43-home-page)|
| US05 | Sign Up | High | As a Guest, I want to register myself into the system, so that I can authenticate into the system. | 2 |[Issue #105](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?filterQuery=&pane=issue&itemId=142040468&issue=MESW-LES-2025%7CH%7C105)||[Sign Up Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#42-registration-page)|
| US06 | Sign In | High | As a Guest, I want to authenticate myself into the system, so that I can access privileged content. | 2 |[Issue #104](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?filterQuery=&pane=issue&itemId=142040024&issue=MESW-LES-2025%7CH%7C104)||[Login Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#41-login-page)|
| US07 | Recover Password | Medium | As a Guest, I want to recover my password so that I don't lose access to my account. | 2 | [Issue #23](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?pane=issue&itemId=137964551&issue=MESW-LES-2025%7CH%7C23) ||[Login Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#41-login-page)|
| US08 | Sign In using OAuth API | Low | As a Guest, I want to sign in using my Google or Facebook account, so that i can access the full experience without needing to create a new account from scratch. | 2 |[Issue #106](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=142042699&issue=MESW-LES-2025%7CH%7C106)||[Login Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#41-login-page)|

### 2.3. Authenticated User

| Identifier | Name | Priority | Description | Size | Issue Link | Acceptance Test | Mockup |
|------------|------|----------|-------------|------|------------|--|--|
| US09 | View Profile | High | As an Authenticated User, I want to view my profile, so that I can review and manage my personal information. | 3 |[Issue #91](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=140717773&issue=MESW-LES-2025%7CH%7C91)||[Profile Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#48-user-profile-page)|
| US10 | Edit Profile | High | As an Authenticated User, I want to edit my profile details, so that my profile can be kept up to date. | 3 |[Issue #92](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=140726257&issue=MESW-LES-2025%7CH%7C92)||[Profile Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#48-user-profile-page)|
| US11 | Log Out | High | As an Authenticated User, I want to log out of my account, so that I can safely exit the platform. | 1 |[Issue #103](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?pane=issue&itemId=142038829&issue=MESW-LES-2025%7CH%7C103)|| - |
| US12 | Delete Account | Low | As an Authenticated User, I want to delete my account, so that I remove my personal information from the system. | 1 |[Issue #37](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=137965736&issue=MESW-LES-2025%7CH%7C37)|| - |
| US13 | View Courses Page | High | As an Authenticated User, I want to view the list of courses and filter them, so that I can easily find programs that match my specific criteria. | 6 | [Issue #69](https://github.com/orgs/MESW-LES-2025/projects/8/views/5?pane=issue&itemId=139834061&issue=MESW-LES-2025%7CH%7C69)||[Explore Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#44-explore-page)|
| US14 | View Universities Page | High | As an Authenticated User, I want to view the list of universities and filter them, so that I can explore different institutions and find the best fit. | 6 |[Issue #96](https://github.com/orgs/MESW-LES-2025/projects/8/views/5?pane=issue&itemId=140803130&issue=MESW-LES-2025%7CH%7C96)||[Explore Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#44-explore-page)|
| US15 | View Scholarships Page | Medium | As an Authenticated User, I want to view the list of scholarships and filter them, so that I can discover funding opportunities that match my profile. | 6 |[Issue #28](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=137964651&issue=MESW-LES-2025%7CH%7C28)|||
| US16 | View Course Details | High | As an Authenticated User, I want to view detailed information about a specific course, so that I can learn about curriculum, requirements, and costs before making a decision. | 3 |[Ussue #122](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=&pane=issue&itemId=143194860&issue=MESW-LES-2025%7CH%7C122)||[Course Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#46-course-detail-page)|
| US17 | View University Details | High | As an Authenticated User, I want to view detailed information about a specific university, so that I can learn about its programs, location, facilities, and contact information. | 3 |[Issue #121](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=&pane=issue&itemId=143189932&issue=MESW-LES-2025%7CH%7C121)||[University Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#45-university-detail-page)|
| US18 | View Scholarship Details | Medium | As an Authenticated User, I want to view detailed information about a specific scholarship, so that I can understand eligibility requirements, application deadlines, and award amounts. | 3 | [Issue #28](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=137964651&issue=MESW-LES-2025%7CH%7C28) |||
| US19 | Student Reviews | High | As an Authenticated User, I want to write and manage my reviews and read others reviews to know more opinions about courses and universities. | 6 |[Issue #94](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=140757553&issue=MESW-LES-2025%7CH%7C94)|| - |
| US20 | Favorites list | High | As an Authenticated User, I want to view, add and remove my favorite courses to always keep track of my choices and possibilities. | 3 |[Issue #95](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?pane=issue&itemId=140762010&issue=MESW-LES-2025%7CH%7C95)||[Profile Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#48-user-profile-page)|
| US21 | Subscribe to premium | Medium | As an Authenticated User, I want to subscribe to the premium service to access premium features like personalized suggestions and entry rate previsions | 13 | [Issue #150](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=iterations%3A%40current&pane=issue&itemId=143568545&issue=MESW-LES-2025%7CH%7C150)|| - |

### 2.4. Administrator

| Identifier | Name | Priority | Description | Size | Issue Link | Acceptance Test | Mockup |
|------------|------|----------|-------------|------|------------|--|--|
| ADM01 | Manage Users | Medium | As an Admin, I want to view, deactivate, or delete user accounts, so that I can maintain security and compliance. | 2 | [Issue #126](https://github.com/MESW-LES-2025/H/issues/126) ||[Users Management Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#49-users-management-page)|
| ADM02 | Reset User Passwords | Medium | As an Admin, I want to reset passwords for users who have account access issues, so I can assist them quickly. | 1 | [Issue #127](https://github.com/MESW-LES-2025/H/issues/127) ||[Users Management Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#49-users-management-page)|
| ADM03 | Manage Universities | High | As an Admin, I want to add, edit, and delete universities, so that the platform accurately reflects all available institutions. | 3 |  [Issue #38](https://github.com/MESW-LES-2025/H/issues/38) ||[Universities Management Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#410-universities-management-page)|
| ADM04 | Manage Courses | High | As an Admin, I want to add, edit, and delete courses, so that the platform accurately reflects all available programs. | 3 |  [Issue #38](https://github.com/MESW-LES-2025/H/issues/38) ||[Courses Management Page Mockup]](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#411-courses-management-page)|
| ADM05 | Manage Scholarships | High | As an Admin, I want to create, update, and remove scholarship offerings, so that funding opportunities are timely and relevant. | 2 |  [Issue #38](https://github.com/MESW-LES-2025/H/issues/38) || - |
| ADM05 | View Analytics Dashboard | Medium | As an Admin, I want to view reports and analytics on platform usage, course popularity, and application trends, so that I can make informed decisions. | 3 | [Issue #128](https://github.com/MESW-LES-2025/H/issues/128) || - |
| ADM06 | Moderate Reviews | Medium | As an Admin, I want to moderate reviews and remove inappropriate content, so that the platform maintains a respectful and trustworthy environment. | 2 | [Issue #39](https://github.com/MESW-LES-2025/H/issues/39) ||[Reviews Management Page Mockup](https://github.com/MESW-LES-2025/H/wiki/User-Interface-Design#412-reviews-management-page)|

### 2.5. Premium User

| Identifier | Name | Priority | Description | Size | Issue link | Acceptance Test | Mockup |
|------------|------|----------|-------------|------|------------|--|--|
| PREM01 | Access Personalized Suggestions | Medium| As a Premium User, I want to receive personalized suggestions, so that I can discover options relevant to my specific preferences and history. | TBD |[Issue #41](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=iterations%3A%40current&pane=issue&itemId=137965907&issue=MESW-LES-2025%7CH%7C41)|| - |
| PREM02 | Access Entry Probability | Medium| As a Premium User, I want to see my personalized probability of entry for a course, so that I can gauge my likelihood of acceptance before applying. | TBD |[Issue #40](https://github.com/orgs/MESW-LES-2025/projects/8/views/1?filterQuery=iterations%3A%40current&pane=issue&itemId=137965857&issue=MESW-LES-2025%7CH%7C40)|| - |
| PREM03 | Cancel Subscription |Medium | As a premium user, I want to cancel my subscription so that I don't pay for a service I don't use anymore | TBD | [Issue #42](https://github.com/orgs/MESW-LES-2025/projects/8/views/3?pane=issue&itemId=137965944&issue=MESW-LES-2025%7CH%7C42)|| - |
