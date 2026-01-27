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

<img width="1069" height="718" alt="image" src="https://github.com/user-attachments/assets/f967896d-0f06-4cac-bb3f-0ae44adbff11" />

<img width="1071" height="721" alt="image" src="https://github.com/user-attachments/assets/6b36e303-cf9a-45c3-9e2c-599ab5c9cb85" />

<img width="1078" height="718" alt="image" src="https://github.com/user-attachments/assets/fd1618ac-212f-44d7-a9ce-0572c7357994" />

<img width="1078" height="723" alt="image" src="https://github.com/user-attachments/assets/ff8e35d7-a61d-4cfb-b2fd-0ce07ecf1fc9" />

<img width="1080" height="721" alt="image" src="https://github.com/user-attachments/assets/7151e518-0c41-4f9f-a3a6-a873b9bd282a" />

<img width="1077" height="718" alt="image" src="https://github.com/user-attachments/assets/744f4d19-5006-47dd-a89c-9a00acd56e5a" />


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

https://github.com/user-attachments/assets/77830f7b-1c44-4700-80c4-5d92c40ef278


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

---
## 5.2 Frontend Implementations

| Feature Area | Implementations |
|--------------|-----------------|
| **Admin Dashboard** | Complete Admin Analytics Dashboard (ADM05) implementation with reports and analytics on platform usage, course popularity, and application trends; Admin Page Routes setup; visual reports for data-driven decision making; Feature/admin dashboard interface for administrative operations. |
| **Premium Subscription Features** | Premium Subscription Flow (US21) with comprehensive frontend unit tests; Subscription Page with payment integration; Cancel Subscription feature with proper UI feedback and confirmation flow for premium users who want to cancel their subscription; Entry probability calculator interface for premium users; Personalized recommendations display for premium users based on preferences and history. |
| **Profile Management** | Complete Profile page implementation allowing users to complete their profile after registration with personalization options (name, location, preferences, profile image); Profile editing functionality; Change Password interface; Delete Account feature with confirmation dialogs. |
| **Authentication & Security** | Password Recovery flow with email verification; OAuth integration UI for Sign In using Google and Facebook accounts; Authentication state management across the application; Admin Password Reset functionality interface. |
| **University & Course Management** | "Explore Courses" Frontend with dynamic course listings; Manage University Data interface for administrators to add or edit university information; S3 Bucket integration for media storage (university/course images). |
| **User Management (Admin)** | Admin interface to view, deactivate, or delete user accounts for security and compliance; User list with filtering and search capabilities; Reset User Passwords interface for admins to assist users with account access issues. |
| **Content Moderation** | Moderate Reviews interface for administrators to review and remove inappropriate content, maintaining a respectful community environment. |
| **User Experience & Design** | Tab icon set to Iernia logo; Responsive layout and styling improvements; Loading states and error handling; FAQs section for user support and self-service help. |
| **Testing & Quality Assurance** | Comprehensive acceptance tests implementation; User Profile acceptance tests; University and Course acceptance tests; Frontend unit tests for critical features. |

## 5.3 Backend Implementations

| Feature Area | Implementations |
|--------------|-----------------|
| **Admin Features** | Admin Analytics Dashboard API (ADM05) with endpoints for platform usage statistics, course popularity metrics, and application trends; User Management API for viewing, deactivating, and deleting user accounts with security and compliance controls; Feature/admin dashboard backend services. |
| **Premium Subscription System** | Premium Subscription Flow backend (US21) with payment processing integration; Subscription management endpoints; Cancel Subscription API with proper cleanup, notifications, and payment cancellation handling; Entry probability calculation algorithm for premium users; Personalized recommendations engine based on user history and preferences. |
| **Authentication & Security** | Change Password implementation with validation and security checks; Password Recovery service with secure token generation and email delivery; OAuth API integration for Google and Facebook authentication; Session management and token refresh mechanisms; Admin Password Reset API (ADM02) for administrators to reset user passwords securely. |
| **User Management** | User profile CRUD operations; Account deletion with cascading data cleanup (Bug fix #171); Profile completion validation; User data integrity checks; Admin endpoints to view, deactivate, and delete user accounts. |
| **Content Management** | University and Course data management APIs; FAQs content delivery; S3 Bucket backend integration for media file handling and storage. |
| **Content Moderation** | Review moderation API for administrators to flag and remove inappropriate content; Moderation logging and audit trail; Content filtering and validation. |
| **Data & Analytics** | Analytics data collection and aggregation; Reporting services for admin dashboard; Performance metrics tracking. |
 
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

<img width="1074" height="720" alt="image" src="https://github.com/user-attachments/assets/0f7819eb-b53d-423b-b15a-fbf6778f8259" />

<img width="1078" height="724" alt="image" src="https://github.com/user-attachments/assets/3a6f1c52-8f56-425e-9762-2023ed58cdfb" />

<img width="1081" height="727" alt="image" src="https://github.com/user-attachments/assets/968d4ebe-d97c-4350-a872-4bb869b69609" />

<img width="1086" height="732" alt="image" src="https://github.com/user-attachments/assets/918385be-6db8-45cf-aaf8-f0b88da76af1" />

<img width="1081" height="727" alt="image" src="https://github.com/user-attachments/assets/1ca36f49-0ba6-4fd1-a409-e4a54475719f" />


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