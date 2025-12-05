# **Project Iterations**

This document provides a detailed overview of the project’s evolution across iterations, highlighting progress, refinement of the development workflow, and key improvements implemented by the team.  
Each sprint is documented through backlog snapshots, delivered features, retrospective analysis, and structured improvement actions that guide the team toward higher process maturity.

---

# **1. Iteration 1**

## **Start of Iteration 1**

Iteration 1 marked the official start of the development phase for **Lernia**, establishing the technical foundations upon which the platform would grow.  
The Sprint Backlog consisted of a well-defined set of essential tasks spanning both the frontend and backend, aimed at creating a cohesive, functional, and scalable baseline.

### **Scope of the Sprint**

The work planned for this iteration covered four main areas:

#### **Frontend Foundations**

- Development of initial core screens (Login, Registration, University, Course, and Profile pages)
    
- Setup of Angular project structure, routing, and styling conventions
    
- Establishment of the component hierarchy and initial UI navigation flow
    

#### **Backend Foundations**

- Setup of the Spring Boot project and environment
    
- Implementation of User Registration and Login endpoints
    
- Creation of the database schema and persistence layer
    
- Definition of DTO structures and API response conventions
    

#### **Cross-cutting Setup**

- Initial domain modelling
    
- Folder structure alignment between frontend and backend
    
- Shared development conventions (naming, formatting, commit rules)
    

Two items in the backlog had no assignee due to permission limitations when adding **Gessica** as a collaborator.

---

### **Initial Sprint Backlog Visualization**

![Sprint Backlog Start](https://github.com/user-attachments/assets/2306fa0d-308e-48e1-8632-670b6f9a54d3)

At the beginning of the sprint, all tasks were located in the **To Do** column.  
No work had started yet, as the team first aligned on architecture, role distribution, and workflows to ensure a strong and synchronized start.

This structured preparation allowed the team to approach implementation with clarity, reducing the likelihood of refactoring later in the project.

---

## **Closing Iteration 1**

### **Sprint Review**

The Sprint Review showcased a significant amount of progress for a first iteration.  
The team delivered a stable and coherent version of the platform’s foundations, successfully implementing all core features planned for the sprint.

### **Deliverables Presented**

- A complete **demo video** summarizing the work completed
    
- A written summary of results and deviations
    
- A comparison between **planned vs completed** tasks
    
- Board snapshots illustrating the progression from start to finish
    

---

### **Video Demonstration**

A short recorded demonstration was created to present the main features implemented during the sprint:

[https://github.com/user-attachments/assets/3ef2bada-4201-428c-a064-792fe7e7e6c3](https://github.com/user-attachments/assets/3ef2bada-4201-428c-a064-792fe7e7e6c3)

---

## **Developed Features Summary**

By the end of Iteration 1, the project reached a fully functional baseline enabling the team to move confidently into more complex features in the next sprint.

---

### **Frontend Implementations**

- Fully implemented **Login** and **Registration** pages using Angular
    
- Added **Reactive Form Validation** supporting email or username login
    
- Implemented UX enhancements such as:
    
    - Password visibility toggle
        
    - Guest mode
        
    - Smooth view transitions between login screens
        
- Created placeholders for **University** and **Course** pages
    
- Set up global routing, layout, and UI organization
    
- Applied consistent styling aligned with the Figma design system
    

### **Backend Implementations**

- Established a clean Spring Boot project structure
    
- Created **User Registration** and **Login** backend
        
- Defined initial entities and configured the database persistence layer
    
- Created consistent DTOs to standardize communication with the frontend
        

---

## **Planned vs Delivered Work**

<img width="890" height="996" alt="Sprint Comparison" src="https://github.com/user-attachments/assets/04516cad-1220-4701-bb5c-6cc22074bc78" />

The comparison demonstrates that the team met all planned objectives of the sprint, completing all items initially defined in the Sprint Backlog.

---

# **Sprint Retrospective — Iteration 1**

The team conducted a structured Sprint Retrospective aimed at identifying strengths, weaknesses, and improvement opportunities.  

---

## **Did Well**

- **Strong collaboration and clear communication**, enabling smooth coordination between backend and frontend efforts.
    
- **Effective task prioritization**, ensuring that high-impact features such as authentication and core navigation were implemented early.
    
- **Stable development pace** with tasks evenly distributed across the sprint, avoiding last-minute rushes.


---

## **Do Differently**

- Improve technical preparation before starting development by aligning earlier on the database schema, entity relationships, API structure, and naming conventions.
This will reduce mid-sprint rework and ensure a smoother development flow.
        

---

## **Challenges**

- Designing a **flexible and scalable** data model for institutions, courses, and users.
    
- Setting up the backend environment and ensuring database connectivity across the team.
        

---

# **Improvement Plan for Sprint 2**

The following improvement plan was produced based on the Sprint 1 retrospective, the teachers' evaluation criteria, and the team’s internal feedback.  
Each action follows the **SMART** methodology (Specific, Measurable, Achievable, Relevant, Time-bound) and includes explicit ownership, deadlines, and measurable success indicators.

| Action                                                                             | Responsible              | Deadline              | Success Metric                                                | Status      |
| ---------------------------------------------------------------------------------- | ------------------------ | --------------------- | ------------------------------------------------------------- | ----------- |
| Finalize the complete database schema before development starts                    | Samuel            | First days of Sprint 2 | Backend starts without needing mid-sprint schema fixes        | Completed |
| Assign **all** issues immediately during sprint planning to avoid unowned work     | Entire Team                | Sprint 2 Planning     | 100% backlog items assigned                                   | Completed   |
| Introduce two weekly alignment check-ins (15 minutes) for blockers & progress      | Entire Team              | Weekly                | Fewer unplanned delays; reduced cross-team blockers           | Completed   |
| Begin implementing automated API unit tests (auth module first)                    | Entire Team             | End of Sprint 2       | ≥ 3 automated tests created and running in CI                 | Completed    |
| Improve task breakdown to avoid oversized items (tasks ≤ 1 day each)               | Entire Team              | Sprint 2 Planning     | 90% of tasks completed within one working day                 | Completed |
| Improve wiki structure and content clarity (Product Vision, US, Acceptance Tests)  | Ana Carolina           | Entire Sprint 2       | Wiki fully updated, consistent, and matches project status    | Completed     |
| Add acceptance criteria (Given/When/Then) to **all** User Stories                  | Ana Carolina              | Sprint 2              | 100% of US follow standard format                             | Completed |
| Attach UI mockups to each User Story                                               | Ana Carolina            | Mid-Sprint 2          | All US contain at least 1 visual reference                    | Completed     |
| Link every User Story → Acceptance Test → Implementation                           | Entire Team              | End of Sprint 2       | Each US cross-referenced with tests and PRs                   | Completed     |
| Start creating unit tests (backend + frontend)                                     | Entire Team | Sprint 2              | At least 5 unit tests created                                 | Compleetd     |
| Set up formal product releases with GitHub tags (v0.1, v0.2...)                    | Entire Team                | End of Sprint 2       | First tagged release created                                  | Planned     |
| Add changelogs and “What’s New” summaries for each sprint release                  | Entire Team                     | Sprint 2 Release      | Clear record of changes per sprint available to PO            | Planned     |
| Deploy frontend to Vercel (staging + production environments)                      | Entire Team            | Sprint 2              | Public URLs available and documented in wiki                  | Planned     |
| Deploy backend to Railway/Render with staging & production                         | Entire Team             | Sprint 2              | Two running environments reflecting develop/main              | Planned     |
| Create CI/CD pipelines (GitHub Actions) for build, lint, and tests                 | Entire Team | Sprint 2              | Pipeline running on each PR                                   | Completed    |
| Connect commits to issues (#ID) and organise board with labels/milestones          | Entire Team                | Entire Sprint 2       | Project board becomes fully structured and traceable          | Completed |
| Implement missing backend endpoints (login/register)    | Maria & Samuel             | Sprint 2              | Base CRUD available for upcoming US                           | Completed |
| Connect frontend pages to backend endpoints for functional navigation flow         | Entire Team            | Sprint 2              | Flow fully working                | Completed     |


These actions address the improvement points identified and reflect the team’s commitment to continuous, measurable progress.

---

# **2. Iteration 2**

## **Start of Iteration 2**

<img width="537" height="821" alt="Iteration 2 Start" src="https://github.com/user-attachments/assets/caf3a0d2-149f-44a0-b9b0-536e6f54010b" />


The team’s focus shifted from system setup to expanding functionality, refining the user interface, and improving the connection between frontend and backend components.

### **Main Goals for the Sprint**

- Enhance navigation and consistency across frontend pages
    
- Increase backend reliability and data retrieval capabilities
    
- Implement new features planned in the Product Backlog
    
- Strengthen alignment between visual design and functional behavior
    
- Prepare the platform for search, filters, and more complex logic in future sprints


# **Closing Iteration 2**


### **Sprint Review**

In this sprint, the team improved the overall organization of the project, including the database structure, added the CI/CD pipeline, and enhanced testing with both unit and acceptance tests. We also implemented new features such as a search page and filters, ensuring quality and stability across the board.

### **Deliverables Presented**
    
- A written summary of results and deviations
    
- A comparison between **planned vs completed** tasks
    
- Board snapshots illustrating the progression from start to finish


## **Developed Features Summary**

By the end of Iteration 2, the team made meaningful progress in both frontend and backend domains.

---

### **Frontend Implementations**

- Implemented a search page to improve user navigation.
- Added filtering functionality to allow users to refine search results for courses and universities.
- Improved the test coverage with acceptance tests running in Firefox.
- Connected frontend to backend via RESTful APIs, enabling dynamic data exchange and interaction between user interface and server logic.

### **Backend Implementations**

- Enhanced the database structure for better organization and performance.
- Established a CI/CD pipeline incorporating Maven builds and automated testing.
- Developed unit tests to validate integration and system behavior.

---

## **Planned vs Delivered Work**

<img width="546" height="833" alt="image" src="https://github.com/user-attachments/assets/7045721d-b24e-4173-8f4b-f3f32284f064" />

The comparison demonstrates that the team didn't met all planned objectives of the sprint, having some items regarding the backend implementation of the filter in the "In Progress" column.

---


---

# **Sprint Retrospective — Iteration 2**

The team conducted a structured Sprint Retrospective aimed at identifying strengths, weaknesses, and improvement opportunities.  

---

## **Did Well**

- **CI/CD pipeline was set up and running**, automating unit and acceptance tests that improved code quality.﻿

- **Backend and frontend integration**, enabling seamless interaction between user interface and server.﻿

- **Improved database structure**, laying a solid foundation for future development.﻿

- **Enhanced project documentation** for issues, user stories, and the wiki to improve clarity, consistency, and accessibility.
---

## **Do Differently**

- Improve development pace to avoid missing sprint plans and last-minute work, allowing more time for testing and refinement.

- Plan tasks more effectively by breaking down features into smaller, manageable units to ensure steady progress.

---

## **Challenges**

- Pipeline errors due to network restrictions and firewall settings from FEUP﻿, which blocked some automated CI/CD checks from completing successfully.
- Coordinating remote collaboration and task division﻿ under time constraints challenged workflow efficiency and communication fluidity.        

---

# **Improvement Plan for Sprint 3**

The following improvement plan was produced based on the Sprint 2 retrospective, the teachers' evaluation criteria, and the team’s internal feedback.  
Each action follows the **SMART** methodology (Specific, Measurable, Achievable, Relevant, Time-bound) and includes explicit ownership, deadlines, and measurable success indicators.

| Action                                                                             | Responsible              | Deadline              | Success Metric                                                | Status      |
| ---------------------------------------------------------------------------------- | ------------------------ | --------------------- | ------------------------------------------------------------- | ----------- |
| Finish Filters Implementation on backend                 | Gessica           | Sprint 3  | Filter functionality fully implemented, tested, and documented, with successful API responses validating the filter behavior| Planned
Deploy frontend to Vercel (staging + production environments) |	Entire Team|	Sprint 3 | Public URLs available and documented in wiki	|Planned
Deploy backend to Railway/Render with staging & production|	Entire Team	|Sprint 3	|Two running environments reflecting develop/main|	Planned

These actions address the improvement points identified and reflect the team’s commitment to continuous, measurable progress.

---


# **3. Iteration 3**

## **Start of Iteration 3**

Building upon the work of Iterations 1 and 2, this sprint introduces advanced user capabilities, strengthens the connection between UI and backend logic, and consolidates the platform’s identity through visual and behavioural refinement.

The start of this iteration reflects a mature development workflow where user stories, tasks, acceptance tests, and UI components are fully aligned, and traceability is embedded across all layers of the project.

---

## **Sprint Objectives**

The team defined a clear set of goals for this sprint, focused on delivering **core user-facing functionality**, completing **pending backend features**, and preparing the platform for final evaluation.

### **Primary Objectives**

#### **1. Complete User-Centric Features**

- User Profile finalisation (edit profile, delete account, view/save favourites)
    
- Reviews system (write, manage, and display reviews on university pages)
    
- OAuth login integration for seamless authentication
    
- Consistent navigation and interaction flows across all pages
    

#### **2. Finalise Search & Filtering Engine**

- Complete backend filters (cost of living, language, country, mobility)
    
- Validate university and course filtering logic through acceptance tests
    
- Ensure dynamic, responsive updates on the Explore page
    

#### **3. Prepare Production Infrastructure** - to-do

- Deploy frontend to **Vercel** with staging and production environments
    
- Deploy backend to **Railway/Render**
    
- Document deployment URLs in the wiki
    
- Finalise CI/CD integration with branch protection rules and automated tests
    

#### **4. Strengthen Documentation & Traceability**

- Ensure all User Stories link to Acceptance Tests, Issues, PRs, and commits
    
- Improve wiki structure for final submission
    
- Add missing sections, diagrams, and mockup explanations
    

---

## **Sprint 3 Backlog at Start**

At the start of the iteration, the Sprint Backlog included a complete set of issues covering:

- Reviews system (US19)
    
- Favorites system (US20)
    
- Profile management (US09–US12)
    
- Landing page, About page, and UI refinements (US01, US04)
    
- OAuth login (US08)
    
- Remaining filters (US25–US29)
    
- Deployment and CI/CD tasks
    
- Backend documentation and API structuring


Two screenshots were captured to document the exact state of the Project Board at the start of the iteration.

<div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 1" src="https://github.com/user-attachments/assets/d5dbbb2b-d951-4589-8598-e944ea708cb7" /> </div> <div style="text-align: center; margin-top: 20px; margin-bottom: 20px;"> <img width="690" height="696" alt="Sprint 3 Start - Screenshot 2" src="https://github.com/user-attachments/assets/68aabcc0-038c-40f1-a9c8-b08a8c140400" /> </div>

    

A snapshot of the board showed:

- All tasks placed in **To Do**
    
- Proper labels for User Stories, Tasks, and Priorities
    
- Assigned owners for nearly all issues
    
- Tasks broken down to avoid oversized items


    

This organisation reflects the team’s process maturity and readiness for fast yet controlled execution.
        
---

## **Closing Iteration 3**

### **Sprint Review**

Iteration 3 brought Lernia to a product ready state, closing the main functional gaps and stabilising the platform from both a technical and user experience perspective.

In this sprint, the team:

- Completed the **end to end account lifecycle** (register, login, profile, delete account, logout)
    
- Implemented and connected **favourites** and **reviews** on both backend and frontend
    
- Finalised **search and filtering** for universities and courses
        
- Increased **test coverage** in the Auth module, particularly across services and controllers
    
TO-DO COLOCAR VÍDEO DO SITE!!!!!!!!!!!!!!!!!!

The Sprint Review included a live walkthrough of the main user journeys, from exploring institutions and filtering results to saving favourites, managing reviews and updating the user profile.

### **Deliverables Presented**

At the end of Iteration 3, the team presented:

- A feature complete Lernia platform with:
    
    - Authentication flows (registration, login with username or email, OAuth login, logout)
        
    - Profile page with view, edit and delete account
        
    - Favourites for universities and courses
        
    - Reviews attached to universities and courses
        
    - Explore and search views with advanced filtering
        
- Updated **documentation and wiki**, aligning user stories, acceptance tests, issues and implementation
    
- Updated **CI/CD setup**, running builds and tests on pull requests


## **Developed Features Summary**

# **Frontend Implementations**

|Feature Area|Implementations|
|---|---|
|**Profile Management**|- Completed the full Profile page  <br>- Users can view their own information  <br>- Edit profile details (name, location, job title, profile picture, etc.)  <br>- Delete account with full backend integration  <br>- Profile icon always reflects the authenticated user and routes correctly|
|**Favourites System**|- UI actions to add universities and courses to favourites  <br>- Ability to remove favourites  <br>- Dedicated favourites section inside the Profile page  <br>- Clear visual states for favourited items|
|**Reviews System**|- Create reviews for universities and courses  <br>- Display reviews on the corresponding detail pages  <br>- Allow users to manage their own reviews when authorised  <br>- Forms include validation and user-friendly error messages|
|**Search & Filtering**|- Finalised Explore/Search pages with working filters  <br>- Filters supported: country, language, cost of living, mobility, scholarship, course type  <br>- Dynamic updates based on backend responses  <br>- Improved loading feedback, empty states, and error handling|
|**Global UX & Navigation**|- Refined routing and overall navigation flow  <br>- UI adapts based on authentication state  <br>- Styling and layout polished for consistency with Figma design|

---

# **Backend Implementations**

|Feature Area|Implementations|
|---|---|
|**User Profile & Account Lifecycle**|- Completed all logic in `UserProfileService` and `UserProfileController`  <br>- Retrieve profile by ID or username  <br>- Retrieve authenticated user profile via security context  <br>- Update profile using `UserProfileRequest` and `UserProfileResponse` DTOs  <br>- Added **delete account** functionality in `AuthService` and `AuthController`|
|**Favourites Module**|- Implemented `FavoritesService` and `FavoritesController`  <br>- Add/remove favourite universities and courses  <br>- Retrieve favourites for a specific user  <br>- Includes entity and user validation before performing updates|
|**Reviews Module**|- Consolidated behaviour across `ReviewService` and `ReviewController`  <br>- Add reviews and course reviews  <br>- Update and delete reviews with permission checks  <br>- List reviews per university or course  <br>- Eligibility rules to ensure users can only review valid entities  <br>- Consistent mapping between entities and DTOs|
|**Search & Filter Backend**|- Completed university and course filtering logic  <br>- Implemented using specification classes and service-layer coordination  <br>- Filters supported: cost of living, scholarships, country, mobility, language, areas of study, duration, course type  <br>- Tested manually and via automated flows to ensure stable API behaviour|
|**Security & Configuration**|- Refined `SecurityConfig` to secure favourites, reviews, and profile endpoints  <br>- Added proper CORS configuration for deployed frontend environments  <br>- Maintained consistent handling of security context and session-based authentication|


#### **Coverage overview**

The tables below provide an overview of unit test coverage for the **Auth module**, focusing exclusively on the components that contain application logic: **controllers** and **services**.  
All values are taken directly from JaCoCo reports.


**1. High-Level Summary**

|Layer|Total Instructions|Missed|Coverage|
|---|---|---|---|
|**Controllers**|447|7|**98%**|
|**Services**|1,407|37|**97%**|


**2. Controller Coverage Breakdown**

|Controller|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyController**|4|0|**100%**|n/a|Fully covered|
|**AuthController**|65|5|**92%**|100%|Some branches not evaluated|
|**CoursesController**|24|0|**100%**|n/a|Fully covered|
|**FavoritesController**|40|0|**100%**|n/a|Fully covered|
|**ReviewController**|262|2|**99%**|90%|Two missed branches|
|**UniversityController**|26|0|**100%**|100%|Fully covered|
|**UserProfileController**|19|0|**100%**|n/a|Fully covered|

✔ **98% coverage** across all controllers


 **3. Service Coverage Breakdown**

|Service|Instructions|Missed|Coverage|Branch Coverage|Notes|
|---|---|---|---|---|---|
|**AreaOfStudyService**|17|0|**100%**|n/a|Fully covered|
|**AuthService**|245|4|**98%**|88%|Minor missing paths|
|**CourseService**|114|1|**100%**|100%|Fully covered|
|**FavoritesService**|204|0|**100%**|100%|Fully covered|
|**ReviewService**|439|0|**100%**|100%|Fully covered|
|**UniversityService**|211|0|**100%**|100%|Fully covered|
|**UserProfileService**|340|33|**80%**|71%|Missing validation & exception branches|


✔ **97% coverage** across all services






## **Planned vs Delivered Work**

<img width="1003" height="873" alt="image" src="https://github.com/user-attachments/assets/7baa42e1-a316-4830-b78b-aff8d722042a" />

<img width="1006" height="874" alt="image" src="https://github.com/user-attachments/assets/306a39ed-459d-4273-a6fc-5cee94023816" />

<img width="1009" height="433" alt="image" src="https://github.com/user-attachments/assets/9c3b3823-61ca-4c7a-be39-08c4a796375a" />


By the end of Iteration 3:

- **Completed**
    
    - Profile flows: view, edit and delete account
        
    - Favourites for universities and courses on both backend and frontend
        
    - Reviews creation, listing and basic management
        
    - Backend filters and frontend integration on Explore
                
    - Extended testing and coverage analysis
        


# **Sprint Retrospective - Iteration 3**

### **Did Well**

- Delivered a **feature complete platform**, covering the main user journeys defined in the product vision.
        
- Improved **test coverage** on the Auth module, especially in core services and controllers.
    
- Added **traceability**, linking user stories, acceptance tests, issues and pull requests.
    
- Kept the project board structured and up to date, simplifying sprint tracking and communication.
    

---

### **Do Differently**
    
- Explicitly reserve time for **non functional aspects** like performance, accessibility and usability in each sprint.
    
- Reduce context switching by grouping work by domain area so that each developer can drive a feature end to end.
    

---

### **Challenges**

- Balancing new features, bug fixing and tests within a limited timeframe.
            

---

# **Improvement Plan After Iteration 3**


|Action|Responsible|Timeline|Success Metric|Status|
|---|---|---|---|---|
|Increase Unit Test Coverage|Entire Team|Future Work|Unit tests cover add/remove/error paths; backend service & controller coverage above 80 percent|Future|
|Expand Acceptance Test Suite|Entire Team|Future Work|All Acceptance Tests (ATCs) automated in CI, covering authentication, profile, favourites, reviews, and filters|Future|
|**End All Remaining Issues from Iteration 3**|Entire Team|Start of Next Iteration|All open issues fully implemented, reviewed, tested, and merged into `main`|Pending|

