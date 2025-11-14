| Identifier | Description | 
|---|---|
| User  | A generic entity that represents any person interacting with the system. |
| Unauthenticated User | User without account. Can freely browse the catalog of courses and institutions, use filters, and view detailed pages, but cannot save favorites, compare courses, or leave feedback. Can register or log in to access more features. |
| Authenticated User | An authenticated user (with an account created via email, Google, or Microsoft). Can do everything a Visitor can plus: save courses as favorites, create personalized lists, compare courses, and (in future versions) leave reviews or ratings. |
| Administrator | A user with full administrative permissions. Can manage the catalog, approve or edit imported data, manually create or edit institutions and courses, manage users and roles, and configure taxonomies (areas, regions, etc.). |
| OAuth API | API used to register and authenticate users. |

## Project's user stories

### General User Stories

| Title | Priority | Description | Responsible | Issue Link |
|-------|----------|-------------| --------- |--------- |
| Account Creation | High | As a user, I want to create an account so that I can have access to my preferences || [url](https://github.com/MESW-LES-2025/H/issues/1) |
| Sign in | High | As a user, I want to enter my account so that I can have access to my preferences ||[url](https://github.com/MESW-LES-2025/H/issues/3)|
| Password Recovery | High | As a user, I want to recover my account if I forget my password so that I don't lose access | ||
| Filter by Cost of Living | High | As a user, I want to filter the courses by cost of living so that I can filter which results fit my budget | ||
| Filter by Country | High | As a user, I want to filter the courses by country so that I can see the countries I am interested in | ||
| Filter by Mobility | Medium | As a user, I want to filter the universities by availability of public transport so that I can see the universities I can commute easily to | ||
| Filter by Language | High | As a user, I want to filter universities by language of instruction so that I can study in a language I am comfortable with | ||
| View Scholarships | High | As a user, I want to see available scholarships for each university so that I can plan financially | ||
| Search by Name | High | As a user, I want to search universities by name so that I can quickly find the one I am looking for | ||
| View University Page | High | As a user, I want to view the university page so that I can see what is the academic offer, the contact info and more information||[url](https://github.com/MESW-LES-2025/H/issues/4)|
| View Course Page | High | As a user, I want to view the course page so that I can see what the syllabus, admission requirements and other information || [url](https://github.com/MESW-LES-2025/H/issues/1) |
| View Course List | High | As a user, I want to see the list of available courses for each university so that I can explore my study options || [url](https://github.com/MESW-LES-2025/H/issues/4)|
| View Admission Requirements | High | As a user, I want to see admission requirements for each course so that I can understand eligibility criteria || [url](https://github.com/MESW-LES-2025/H/issues/1) |

### Logged User Stories

| Title | Priority | Description | Responsible | Issue Link |
|-------|----------|-------------| ---------- |---------- |
| View Profile | High | As a logged user, I want to view my profile so that I have access to my data and my preferences | | [url](https://github.com/MESW-LES-2025/H/issues/2)|
| Write University Review | Medium | As a logged user, I want to review my university so that other students can have honest opinions about it | ||
| Read Student Reviews | High | As a logged user, I want to see reviews by another students so that I can have honest opinions about the universities | ||
| Manage Reviews | Medium | As a logged user, I want to edit or delete my reviews so that I can update my opinion if necessary | ||
| Save Favorite Universities | Medium | As a logged user, I want to save my favorite universities so that I have direct access to them | ||
| Manage Favorites List | Medium | As a logged user, I want to manage my list of favorite universities so that I can add or remove them anytime | ||
| Change Password | High | As a logged user, I want to change my password so that my account remains secure | ||
| Profile Editing | High | As a logged user, I want to edit my profile so that I keep my personal information updated | ||
| Account Deletion| High | As a logged user, I want to delete my account so I can remove my personal data and stop using the service | ||

## Administrator Stories

| Title | Priority | Description | Responsible | Issue Link |
|-------|----------|-------------| ---------- |---------- |
| Manage University Data | High | As an administrator, I want to add or edit university information so that the data on the platform stays accurate and up to date | ||
| Moderate Reviews | High | As an administrator, I want to moderate reviews and remove inappropriate content so that the community maintains a respectful environment | ||

### Premium User Stories

| Title | Priority | Description | Responsible | Issue Link |
|-------|----------|-------------|------------ |------------ |
| Access Predictive Analytics | Low | As a premium user, I want to access predictive analytics (e.g., chances of admission) so that I can make better-informed decisions | ||
| Receive Personalized Suggestions | Medium | As a premium user, I want to receive personalized course suggestions based on my profile and previous activity |||
| Cancel Subscription| Medium | As a premium user, I want to cancel my subscription so that I don't pay for a service I don't use anymore | ||
