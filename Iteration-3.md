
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

