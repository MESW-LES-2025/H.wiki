# **Iteration 4**

## **1. Start of Iteration 4**

Iteration 4 marks the final development cycle of the project and focuses on **feature completion, robustness, and strategic expansion**.  
Following the consolidation of core functionality in Iteration 3, this sprint introduces a mix of high-priority user-facing features and exploratory premium functionalities, while ensuring all work aligns with the project’s final evaluation requirements.

This iteration prepares Lernia for **production readiness**, **non-functional improvements**, and **additional user scenarios** not yet covered in previous sprints.

---

## **2. Sprint Objectives**

The team defined the following objectives for Iteration 4, grouped by strategic priority and user impact.

### **2.1 High-Priority Objectives**

#### **1. Password Recovery (User Story)**

_“As a user, I want to recover my account if I forget my password so that I don’t lose access.”_  
This feature ensures account accessibility and aligns with standard authentication requirements for modern platforms.

#### **2. Manage University Data (Administrator)**

_“As an administrator, I want to add or edit university information so that the platform data stays accurate and up to date.”_  
Supports administrative maintenance workflows and long-term platform scalability.

#### **3. Moderate Reviews (Administrator)**

_“As an administrator, I want to moderate reviews and remove inappropriate content so that the community maintains a respectful environment.”_  
Introduces quality control mechanisms critical for real-world deployment.

---

### **2.2 Medium-Priority Objective**

#### **4. Filter by Mobility**

_“As a user, I want to filter universities by availability of public transport so that I can easily find institutions I can commute to.”_  
Expands the filtering engine by adding mobility-related criteria.

---

### **2.3 Low-Priority (Premium) Objectives**

#### **5. Access Predictive Analytics**

_“As a premium user, I want to access predictive analytics (e.g., chances of admission) so that I can make better-informed decisions.”_  
This is an exploratory feature, designed as a future-proof extension for data-driven insights.

#### **6. Receive Personalized Suggestions**

_“As a premium user, I want personalized course suggestions based on my profile and activity.”_  
Supports long-term personalization strategies and user retention.

#### **7. Cancel Subscription**

_“As a premium user, I want to cancel my subscription so that I don’t pay for a service I no longer use.”_  
Completes the premium-service lifecycle and ensures compliance with ethical subscription models.

---

## **3. Sprint 4 Backlog at Start**

At sprint start, the Backlog contained the following User Stories:

|Priority|User Story|Description|
|---|---|---|
|**High**|Password Recovery|Account recovery flow for forgotten passwords|
|**High**|Manage University Data|Admin creation and editing of university data|
|**High**|Moderate Reviews|Admin moderation of inappropriate reviews|
|**Medium**|Filter by Mobility|Filter universities by public transport availability|
|**Low (Premium)**|Predictive Analytics|Admission likelihood and analytics insights|
|**Low (Premium)**|Personalized Suggestions|Course suggestions based on user behaviour|
|**Low (Premium)**|Cancel Subscription|Subscription cancellation flow|

### **Initial Status**

- All items are currently in **To Do**.
    
- No tasks have started yet.
    
- Prioritisation reflects a balance between required platform completeness (high priority) and exploratory enhancements (low priority).
    
- These items will be decomposed into technical tasks and acceptance tests at sprint planning.


---

## 4. Closing Iteration 4

### 4.1 Sprint Review

Iteration 3 brought Lernia to a **feature-complete** state for the main user journeys, closing the remaining functional gaps and stabilising the platform.

During this sprint, the team:

- Implemented admin flow and features.
- Implemented premium subscription flow.
- Implemented premium user features: entry probability and personalized suggestions.
- Improved acceptance tests coverage.
- Increased **test coverage** for frontend and backend.
    

**Demo video:**  



### 4.2 Deliverables

- Feature-complete Lernia platform with:
    
    - Authentication flows (registration, login, OAuth login, logout)
        
    - Profile page (view, edit, delete account)
        
    - Favourites for universities and courses
        
    - Reviews attached to universities and courses
        
    - Explore/search views with advanced filters

    - Premium Subscription with simulated payment

    - Premium user features: entry probability and personalized suggestions.
        
- Updated **documentation and wiki**, aligning user stories, acceptance tests, issues, and implementation.
    
- Updated **CI/CD setup**, running builds and tests on pull requests.
    

---

## 5. Developed Features Summary

### 5.1 Code Deployment

Both frontend and backend were deployed using Vercel for the Frontend and Render for the Backend. There are 2 separate environments (production and development) which are linked to main and lernia-dev. Both the environments Auto-Deploy upon PRs made and after the Pipelines run sucessfully

The production environment can be accessed here [Lernia-Production](https://lernia-bopg968gw-samuel-oliveiras-projects-38bf8cc6.vercel.app)

The development environment can be accessed here [Lernia-Development](https://lernia-p6m30q9n4-samuel-oliveiras-projects-38bf8cc6.vercel.app)

### 5.2 Frontend Implementations

|Feature Area|Implementations|
|---|---|
||

---

### 5.3 Backend Implementations

|Feature Area|Implementations|
|---|---|
||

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


### Frontend Code Coverage
<img width="1887" height="913" alt="image" src="https://github.com/user-attachments/assets/f9a6a2ee-1a10-4844-903b-ad63c629cbe8" />

---

## 7. Planned vs Delivered Work


By the end of Iteration 4, the team had:

### Completed

- Admin page with universities, users, courses and reviews management.
- Premium users with features like entry probability and personalized suggestions.
- Bug fixes
- Improved design 
    

The remaining work is mainly related to non-functional aspects and further expansion of automated testing and acceptance coverage, which are planned as follow-up improvements.

---

## 8. Sprint Retrospective — Iteration 4

### 8.1 What Went Well

- Delivery of a **feature-complete platform** covering the main user journeys in the product vision.
    
- Increase in **test coverage** for frontend unit tests and acceptance tests.
    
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

## 9. Conclusion

Iteration 4 marks the point at which Lernia becomes functionally complete for all users and its core scenarios, with a strong technical baseline, extensive test coverage, and mature development practices.  
The remaining work focuses on improving documentation and test coverage.