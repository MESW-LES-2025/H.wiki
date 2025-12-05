# **Iteration 3 Report**

## 1. Overview

Iteration 3 consolidated the work from Iterations 1 and 2 and brought **Lernia** close to a product-ready state.  
This sprint focused on completing core user-facing features, finalising the search and filtering engine, strengthening backend–frontend integration, and raising test coverage in preparation for final evaluation.

The iteration started from a mature workflow in which **user stories, tasks, acceptance tests, and UI components were aligned and traceable** across the project.

---

## 2. Sprint Objectives

### 2.1 Primary Goals

#### 1. Complete User-Centric Features

- Finalise **User Profile**: view, edit, and delete account, plus access to favourites.
    
- Implement **Reviews** for universities and courses (creation, management, display).
    
- Integrate **OAuth login** for more flexible authentication.
    
- Ensure consistent navigation and interaction flows across all pages.
    

#### 2. Finalise Search & Filtering Engine

- Complete backend filters for:
    
    - Cost of living
        
    - Language
        
    - Country
        
    - Mobility and related dimensions
        
- Validate filtering behaviour with acceptance tests.
    
- Ensure dynamic, responsive updates on the Explore page.
    

#### 3. Prepare Production Infrastructure

- Deploy frontend to **Vercel** (staging and production).
    
- Deploy backend to **Railway/Render**.
    
- Document deployment URLs in the wiki.
    
- Finalise CI/CD integration with branch protection and automated tests.
    

#### 4. Strengthen Documentation & Traceability

- Ensure each User Story links to Acceptance Tests, Issues, PRs, and commits.
    
- Refine wiki structure for final submission.
    
- Add missing diagrams, explanations, and UI mockup references where relevant.
    

---

## 3. Sprint Backlog at Start

At the beginning of Iteration 3, the Sprint Backlog included issues covering:

- **Reviews system** (US19)
    
- **Favourites system** (US20)
    
- **Profile management** (US09–US12)
    
- **Landing page, About page, and UI refinements** (US01, US04)
    
- **OAuth login** (US08)
    
- **Remaining filters** (US25–US29)
    
- Deployment, CI/CD, and backend documentation tasks
    

### 3.1 Board Snapshots

Two screenshots captured the initial state of the board:

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 1" src="https://github.com/user-attachments/assets/d5dbbb2b-d951-4589-8598-e944ea708cb7" /> </div> <div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 2" src="https://github.com/user-attachments/assets/68aabcc0-038c-40f1-a9c8-b08a8c140400" /> </div>

The board showed:

- All work items in **To Do** at sprint start.
    
- Labels distinguishing User Stories, technical tasks, and priorities.
    
- Owners assigned to nearly all issues.
    
- Tasks decomposed to avoid oversized items.
    

This organisation reflects a deliberate effort to support traceability and controlled execution.

---

## 4. Closing Iteration 3

### 4.1 Sprint Review

Iteration 3 brought Lernia to a **feature-complete** state for the main user journeys, closing the remaining functional gaps and stabilising the platform.

During this sprint, the team:

- Completed the **end-to-end account lifecycle**: register, login (username or email), OAuth login, profile, delete account, logout.
    
- Implemented and integrated **favourites** and **reviews** across backend and frontend.
    
- Finalised **search and filtering** for universities and courses.
    
- Increased **test coverage** for the Auth module, focusing on services and controllers.
    

**Demo video:**  
_To be added to the wiki after final recording._

The Sprint Review included a live walkthrough of typical workflows: searching and filtering institutions, saving favourites, managing reviews, and updating or deleting the user profile.

### 4.2 Deliverables

- Feature-complete Lernia platform with:
    
    - Authentication flows (registration, login, OAuth login, logout)
        
    - Profile page (view, edit, delete account)
        
    - Favourites for universities and courses
        
    - Reviews attached to universities and courses
        
    - Explore/search views with advanced filters
        
- Updated **documentation and wiki**, aligning user stories, acceptance tests, issues, and implementation.
    
- Updated **CI/CD setup**, running builds and tests on pull requests.
    

---

## 5. Developed Features Summary

### 5.1 Frontend Implementations

|Feature Area|Implementations|
|---|---|
|**Profile Management**|Full Profile page; users can view their information, edit profile details (name, location, job title, profile image, etc.), and delete their account with backend integration. The profile icon reflects the authenticated user and routes correctly.|
|**Favourites System**|UI to add and remove universities and courses from favourites; dedicated favourites section in the Profile page; clear visual states for favourited items.|
|**Reviews System**|Forms to create reviews for universities and courses; display of reviews on detail pages; ability for authorised users to manage (update/delete) their own reviews; client-side validation and user-friendly error messages.|
|**Search & Filtering**|Finalised Explore/Search pages with working filters for country, language, cost of living, mobility, scholarship, course type, etc.; dynamic updates based on backend responses; improved loading indicators, empty states and error handling.|
|**Global UX & Navigation**|Refined routing and navigation; UI adapts to authentication state; styling and layout aligned with the Figma design, improving visual coherence.|

---

### 5.2 Backend Implementations

|Feature Area|Implementations|
|---|---|
|**User Profile & Account Lifecycle**|Completed logic in `UserProfileService` and `UserProfileController`; retrieval of profile by ID or username; retrieval of authenticated user profile via security context; profile updates using `UserProfileRequest` and `UserProfileResponse` DTOs; delete account implemented in `AuthService` and exposed via `AuthController`.|
|**Favourites Module**|`FavoritesService` and `FavoritesController` handle adding/removing favourite universities and courses, and retrieving a user’s favourites; validation of entities and user identity before updates.|
|**Reviews Module**|Behaviour centralised in `ReviewService` and `ReviewController`; creation, update, and deletion of reviews (including course reviews) with permission checks; listing reviews per university or course; eligibility rules to ensure reviews are attached only to valid entities; consistent mapping between entities and DTOs.|
|**Search & Filter Backend**|Completed filtering logic for universities and courses using specification classes and service-level coordination; filters support cost of living, scholarships, country, mobility, language, areas of study, duration, course type, etc.; behaviour validated through manual and automated flows.|
|**Security & Configuration**|`SecurityConfig` refined to secure profile, favourites, and reviews endpoints; CORS configured to support deployed frontend environments; consistent use of security context for authenticated operations.|

---

## 6. Test Coverage Overview (Auth Module)

The following tables summarise unit test coverage for the **Auth module**, focusing on controllers and services that encapsulate application logic. Values are extracted from JaCoCo reports.

### 6.1 High-Level Summary

|Layer|Total Instructions|Missed|Coverage|
|---|---|---|---|
|**Controllers**|447|7|**98%**|
|**Services**|1,407|37|**97%**|

---

### 6.2 Controller Coverage Breakdown

|Controller|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyController**|4|0|**100%**|n/a|Fully covered.|
|**AuthController**|65|5|**92%**|100%|Some non-critical paths not exercised.|
|**CoursesController**|24|0|**100%**|n/a|Fully covered.|
|**FavoritesController**|40|0|**100%**|n/a|Fully covered.|
|**ReviewController**|262|2|**99%**|90%|Two branches not covered.|
|**UniversityController**|26|0|**100%**|100%|Fully covered.|
|**UserProfileController**|19|0|**100%**|n/a|Fully covered.|

**Result:** 98% overall coverage across controllers.

---

### 6.3 Service Coverage Breakdown

|Service|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyService**|17|0|**100%**|n/a|Fully covered.|
|**AuthService**|245|4|**98%**|88%|Minor paths not exercised.|
|**CourseService**|114|1|**100%**|100%|Fully covered.|
|**FavoritesService**|204|0|**100%**|100%|Fully covered.|
|**ReviewService**|439|0|**100%**|100%|Fully covered.|
|**UniversityService**|211|0|**100%**|100%|Fully covered.|
|**UserProfileService**|340|33|**80%**|71%|Some validation and exception branches still missing tests.|

**Result:** 97% overall coverage across services, with **UserProfileService** as the main remaining opportunity for coverage improvement.

---

## 7. Planned vs Delivered Work

<img width="1003" height="873" alt="image" src="https://github.com/user-attachments/assets/7baa42e1-a316-4830-b78b-aff8d722042a" /> <img width="1006" height="874" alt="image" src="https://github.com/user-attachments/assets/306a39ed-459d-4273-a6fc-5cee94023816" /> <img width="1009" height="433" alt="image" src="https://github.com/user-attachments/assets/9c3b3823-61ca-4c7a-be39-08c4a796375a" />

By the end of Iteration 3, the team had:

### Completed

- Profile flows: view, edit, and delete account.
    
- Favourites for universities and courses (backend and frontend).
    
- Reviews creation, listing, and basic management.
    
- Backend filters and frontend integration on Explore/Search.
    
- Extension of the test suite and coverage analysis for the Auth module.
    

The remaining work is mainly related to non-functional aspects and further expansion of automated testing and acceptance coverage, which are planned as follow-up improvements.

---

## 8. Sprint Retrospective — Iteration 3

### 8.1 What Went Well

- Delivery of a **feature-complete platform** covering the main user journeys in the product vision.
    
- Significant increase in **test coverage** for the Auth module, particularly on services and controllers.
    
- Strong **traceability** between user stories, acceptance tests, issues, and pull requests.
    
- Well-maintained project board, which supported clear tracking and communication.
    

---

### 8.2 What To Do Differently

- Explicitly reserve capacity each sprint for **non-functional concerns** such as performance, accessibility, and usability.
    
- Reduce context switching by grouping work by domain area so that individual developers can drive features end-to-end.
    

---

### 8.3 Challenges

- Balancing new feature development, bug fixing, and test expansion under tight time constraints.
    

---

## 9. Improvement Plan After Iteration 3 (SMART Actions)

|Action|Responsible|Timeline|Success Metric|Status|
|---|---|---|---|---|
|Increase unit test coverage|Entire Team|Future work|Unit tests cover add/remove/error paths; service & controller coverage consistently above 80% for all modules|Future|
|Expand acceptance test suite|Entire Team|Future work|All acceptance tests automated in CI, covering authentication, profile, favourites, reviews, and filters|Future|
|**Resolve all remaining Iteration 3 issues**|Entire Team|Start of next iteration|All open issues fully implemented, reviewed, tested, and merged into `main`|Pending|

---

## 10. Conclusion

Iteration 3 marks the point at which Lernia becomes functionally complete for its core scenarios, with a strong technical baseline, extensive test coverage in the Auth module, and mature development practices.  
The remaining work focuses on strengthening non-functional qualities, broadening automated acceptance coverage, and closing residual issues, positioning the system for final evaluation and future evolution.# **Iteration 3 Report**

## 1. Overview

Iteration 3 consolidated the work from Iterations 1 and 2 and brought **Lernia** close to a product-ready state.  
This sprint focused on completing core user-facing features, finalising the search and filtering engine, strengthening backend–frontend integration, and raising test coverage in preparation for final evaluation.

The iteration started from a mature workflow in which **user stories, tasks, acceptance tests, and UI components were aligned and traceable** across the project.

---

## 2. Sprint Objectives

### 2.1 Primary Goals

#### 1. Complete User-Centric Features

- Finalise **User Profile**: view, edit, and delete account, plus access to favourites.
    
- Implement **Reviews** for universities and courses (creation, management, display).
    
- Integrate **OAuth login** for more flexible authentication.
    
- Ensure consistent navigation and interaction flows across all pages.
    

#### 2. Finalise Search & Filtering Engine

- Complete backend filters for:
    
    - Cost of living
        
    - Language
        
    - Country
        
    - Mobility and related dimensions
        
- Validate filtering behaviour with acceptance tests.
    
- Ensure dynamic, responsive updates on the Explore page.
    

#### 3. Prepare Production Infrastructure

- Deploy frontend to **Vercel** (staging and production).
    
- Deploy backend to **Railway/Render**.
    
- Document deployment URLs in the wiki.
    
- Finalise CI/CD integration with branch protection and automated tests.
    

#### 4. Strengthen Documentation & Traceability

- Ensure each User Story links to Acceptance Tests, Issues, PRs, and commits.
    
- Refine wiki structure for final submission.
    
- Add missing diagrams, explanations, and UI mockup references where relevant.
    

---

## 3. Sprint Backlog at Start

At the beginning of Iteration 3, the Sprint Backlog included issues covering:

- **Reviews system** (US19)
    
- **Favourites system** (US20)
    
- **Profile management** (US09–US12)
    
- **Landing page, About page, and UI refinements** (US01, US04)
    
- **OAuth login** (US08)
    
- **Remaining filters** (US25–US29)
    
- Deployment, CI/CD, and backend documentation tasks
    

### 3.1 Board Snapshots

Two screenshots captured the initial state of the board:

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 1" src="https://github.com/user-attachments/assets/d5dbbb2b-d951-4589-8598-e944ea708cb7" /> </div> <div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 2" src="https://github.com/user-attachments/assets/68aabcc0-038c-40f1-a9c8-b08a8c140400" /> </div>

The board showed:

- All work items in **To Do** at sprint start.
    
- Labels distinguishing User Stories, technical tasks, and priorities.
    
- Owners assigned to nearly all issues.
    
- Tasks decomposed to avoid oversized items.
    

This organisation reflects a deliberate effort to support traceability and controlled execution.

---

## 4. Closing Iteration 3

### 4.1 Sprint Review

Iteration 3 brought Lernia to a **feature-complete** state for the main user journeys, closing the remaining functional gaps and stabilising the platform.

During this sprint, the team:

- Completed the **end-to-end account lifecycle**: register, login (username or email), OAuth login, profile, delete account, logout.
    
- Implemented and integrated **favourites** and **reviews** across backend and frontend.
    
- Finalised **search and filtering** for universities and courses.
    
- Increased **test coverage** for the Auth module, focusing on services and controllers.
    

**Demo video:**  
_To be added to the wiki after final recording._

The Sprint Review included a live walkthrough of typical workflows: searching and filtering institutions, saving favourites, managing reviews, and updating or deleting the user profile.

### 4.2 Deliverables

- Feature-complete Lernia platform with:
    
    - Authentication flows (registration, login, OAuth login, logout)
        
    - Profile page (view, edit, delete account)
        
    - Favourites for universities and courses
        
    - Reviews attached to universities and courses
        
    - Explore/search views with advanced filters
        
- Updated **documentation and wiki**, aligning user stories, acceptance tests, issues, and implementation.
    
- Updated **CI/CD setup**, running builds and tests on pull requests.
    

---

## 5. Developed Features Summary

### 5.1 Frontend Implementations

|Feature Area|Implementations|
|---|---|
|**Profile Management**|Full Profile page; users can view their information, edit profile details (name, location, job title, profile image, etc.), and delete their account with backend integration. The profile icon reflects the authenticated user and routes correctly.|
|**Favourites System**|UI to add and remove universities and courses from favourites; dedicated favourites section in the Profile page; clear visual states for favourited items.|
|**Reviews System**|Forms to create reviews for universities and courses; display of reviews on detail pages; ability for authorised users to manage (update/delete) their own reviews; client-side validation and user-friendly error messages.|
|**Search & Filtering**|Finalised Explore/Search pages with working filters for country, language, cost of living, mobility, scholarship, course type, etc.; dynamic updates based on backend responses; improved loading indicators, empty states and error handling.|
|**Global UX & Navigation**|Refined routing and navigation; UI adapts to authentication state; styling and layout aligned with the Figma design, improving visual coherence.|

---

### 5.2 Backend Implementations

|Feature Area|Implementations|
|---|---|
|**User Profile & Account Lifecycle**|Completed logic in `UserProfileService` and `UserProfileController`; retrieval of profile by ID or username; retrieval of authenticated user profile via security context; profile updates using `UserProfileRequest` and `UserProfileResponse` DTOs; delete account implemented in `AuthService` and exposed via `AuthController`.|
|**Favourites Module**|`FavoritesService` and `FavoritesController` handle adding/removing favourite universities and courses, and retrieving a user’s favourites; validation of entities and user identity before updates.|
|**Reviews Module**|Behaviour centralised in `ReviewService` and `ReviewController`; creation, update, and deletion of reviews (including course reviews) with permission checks; listing reviews per university or course; eligibility rules to ensure reviews are attached only to valid entities; consistent mapping between entities and DTOs.|
|**Search & Filter Backend**|Completed filtering logic for universities and courses using specification classes and service-level coordination; filters support cost of living, scholarships, country, mobility, language, areas of study, duration, course type, etc.; behaviour validated through manual and automated flows.|
|**Security & Configuration**|`SecurityConfig` refined to secure profile, favourites, and reviews endpoints; CORS configured to support deployed frontend environments; consistent use of security context for authenticated operations.|

---

## 6. Test Coverage Overview (Auth Module)

The following tables summarise unit test coverage for the **Auth module**, focusing on controllers and services that encapsulate application logic. Values are extracted from JaCoCo reports.

### 6.1 High-Level Summary

|Layer|Total Instructions|Missed|Coverage|
|---|---|---|---|
|**Controllers**|447|7|**98%**|
|**Services**|1,407|37|**97%**|

---

### 6.2 Controller Coverage Breakdown

|Controller|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyController**|4|0|**100%**|n/a|Fully covered.|
|**AuthController**|65|5|**92%**|100%|Some non-critical paths not exercised.|
|**CoursesController**|24|0|**100%**|n/a|Fully covered.|
|**FavoritesController**|40|0|**100%**|n/a|Fully covered.|
|**ReviewController**|262|2|**99%**|90%|Two branches not covered.|
|**UniversityController**|26|0|**100%**|100%|Fully covered.|
|**UserProfileController**|19|0|**100%**|n/a|Fully covered.|

**Result:** 98% overall coverage across controllers.

---

### 6.3 Service Coverage Breakdown

|Service|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyService**|17|0|**100%**|n/a|Fully covered.|
|**AuthService**|245|4|**98%**|88%|Minor paths not exercised.|
|**CourseService**|114|1|**100%**|100%|Fully covered.|
|**FavoritesService**|204|0|**100%**|100%|Fully covered.|
|**ReviewService**|439|0|**100%**|100%|Fully covered.|
|**UniversityService**|211|0|**100%**|100%|Fully covered.|
|**UserProfileService**|340|33|**80%**|71%|Some validation and exception branches still missing tests.|

**Result:** 97% overall coverage across services, with **UserProfileService** as the main remaining opportunity for coverage improvement.

---

## 7. Planned vs Delivered Work

<img width="1003" height="873" alt="image" src="https://github.com/user-attachments/assets/7baa42e1-a316-4830-b78b-aff8d722042a" /> <img width="1006" height="874" alt="image" src="https://github.com/user-attachments/assets/306a39ed-459d-4273-a6fc-5cee94023816" /> <img width="1009" height="433" alt="image" src="https://github.com/user-attachments/assets/9c3b3823-61ca-4c7a-be39-08c4a796375a" />

By the end of Iteration 3, the team had:

### Completed

- Profile flows: view, edit, and delete account.
    
- Favourites for universities and courses (backend and frontend).
    
- Reviews creation, listing, and basic management.
    
- Backend filters and frontend integration on Explore/Search.
    
- Extension of the test suite and coverage analysis for the Auth module.
    

The remaining work is mainly related to non-functional aspects and further expansion of automated testing and acceptance coverage, which are planned as follow-up improvements.

---

## 8. Sprint Retrospective — Iteration 3

### 8.1 What Went Well

- Delivery of a **feature-complete platform** covering the main user journeys in the product vision.
    
- Significant increase in **test coverage** for the Auth module, particularly on services and controllers.
    
- Strong **traceability** between user stories, acceptance tests, issues, and pull requests.
    
- Well-maintained project board, which supported clear tracking and communication.
    

---

### 8.2 What To Do Differently

- Explicitly reserve capacity each sprint for **non-functional concerns** such as performance, accessibility, and usability.
    
- Reduce context switching by grouping work by domain area so that individual developers can drive features end-to-end.
    

---

### 8.3 Challenges

- Balancing new feature development, bug fixing, and test expansion under tight time constraints.
    

---

## 9. Improvement Plan After Iteration 3 (SMART Actions)

|Action|Responsible|Timeline|Success Metric|Status|
|---|---|---|---|---|
|Increase unit test coverage|Entire Team|Future work|Unit tests cover add/remove/error paths; service & controller coverage consistently above 80% for all modules|Future|
|Expand acceptance test suite|Entire Team|Future work|All acceptance tests automated in CI, covering authentication, profile, favourites, reviews, and filters|Future|
|**Resolve all remaining Iteration 3 issues**|Entire Team|Start of next iteration|All open issues fully implemented, reviewed, tested, and merged into `main`|Pending|

---

## 10. Conclusion

Iteration 3 marks the point at which Lernia becomes functionally complete for its core scenarios, with a strong technical baseline, extensive test coverage in the Auth module, and mature development practices.  
The remaining work focuses on strengthening non-functional qualities, broadening automated acceptance coverage, and closing residual issues, positioning the system for final evaluation and future evolution.