# **System Design**

This section describes how **Lernia** is structured and implemented from a technical and user experience perspective.  
It connects the **product vision** and **requirements** to concrete design decisions in terms of:

- Overall architecture
    
- Technology stack
    
- Frontend and backend structure
    
- Data and persistence
    
- Visual identity and UI mockups
    
- Core navigation flows
    

The goal is to show that the system is not just a collection of screens and endpoints, but a coherent platform that can evolve in a maintainable and scalable way.


---

## **1. Technology Surveys**

The following table summarises the main technologies selected for Lernia and the rationale behind each choice.

|**Component**|**Technology**|**Rationale**|
|---|---|---|
|**Frontend**|**Angular**|Provides a strong component model, built in routing, form handling, and a mature ecosystem. It fits well for building a structured SPA with multiple pages like login, profile, search, course and university detail.|
|**Backend**|**Java Spring Boot**|Spring Boot offers fast setup, production ready defaults, easy REST API development, and good integration with security, validation, and persistence. It matches the team’s prior experience and supports clean layering.|
|**Database**|**PostgreSQL**|PostgreSQL is a stable, open source relational database with strong support for structured data, constraints, and relationships, which fits the academic domain (universities, courses, reviews, taxonomies).|
|**Authentication**|**Spring Security + JWT / OAuth provider**|Ensures secure login for standard accounts, and allows integration with external identity providers in the future (e.g. Google or Microsoft login).|
|**Build & Dependency Management**|**Maven (backend)**, **Angular CLI (frontend)**|Standard tools that automate builds, manage dependencies and ensure reproducible environments.|
|**Hosting / Deployment**|**To be defined** (candidates: Render, Railway or Azure for backend; Vercel or similar static hosting for frontend)|Cloud platforms will allow simple deployment pipelines, separate environments for staging and production, and easier demonstration to the Product Owner.|

The stack was chosen to balance **learning value**, **ecosystem maturity**, and **team familiarity**, while remaining realistic for a course project.


---

## 1. **High Level Architecture**

Lernia follows a **client server architecture** with a clear separation between:

- A **frontend web application** built with **Angular**
    
- A **RESTful backend API** built with **Spring Boot**
    
- A **relational database** using **PostgreSQL**
    

Conceptually, the system can be represented as:

<img width="251" height="620" alt="image" src="https://github.com/user-attachments/assets/5b51b2d6-2f01-4004-9b02-7b8e599bd794" />

This separation allows the team to evolve UI and backend independently, reuse the API in other clients in the future, and scale the system based on demand.

---

## 3. **Frontend Architecture (Angular)**

The frontend is implemented as a **single page application** in Angular. The main design ideas are:

- **Component based structure**  
    Each page (Login, Register, Search, University, Course, Profile) is implemented as a dedicated Angular component and, where appropriate, grouped in feature modules.
    
- **Routing and navigation**  
    Angular Router is used to map URLs to pages, for example:
    
    - `/login` → Login page
        
    - `/register` → Register page
        
    - `/explore` → Search and list view
        
    - `/universities/:id` → University detail
        
    - `/courses/:id` → Course detail
        
    - `/profile` → User profile
        
- **Forms and validation**  
    Reactive Forms support is used on Login and Register pages to validate input on the client side, providing immediate feedback before the API is called.
    
- **Service layer**  
    Angular services handle HTTP calls to the backend (e.g. authentication, universities, courses, favorites), keeping components focused on presentation logic.
    

This organisation keeps the UI modular and easier to extend in future iterations.

---

## 4. **Backend Architecture (Spring Boot)**

The backend follows a **layered architecture** with clear responsibilities:

- **Controller layer**  
    Exposes REST endpoints such as:
    
    - `POST /auth/register`
        
    - `POST /auth/login`
                
    - `GET /universities/{id}`
        
    - `GET /courses/{id}`
        
    - `POST /favorites/universities`
        
    
    Controllers receive requests, trigger service methods and return DTOs to the frontend.
    
- **Service layer**  
    Encapsulates business logic, for example:
    
    - Validating registration and login
        
    - Filtering courses and universities by country, cost of living, language or mobility
        
    - Managing favorites and reviews
        
    - Enforcing rules for premium features
        
- **Repository layer**  
    Uses Spring Data JPA to interact with PostgreSQL. Entities represent core domain concepts such as `User`, `University`, `Course`, `Review`, `Favorite`, and taxonomy tables.
    
- **Security**  
    Spring Security handles authentication and authorization, ensuring that only authenticated users can access private endpoints (profile, favorites, reviews, premium features) and that admin operations are restricted to administrators.
    

This structure supports testability and separation of concerns, and is aligned with typical enterprise style Spring Boot applications.

---

## 5. **Data and Persistence**

Lernia’s data model revolves around a few central entities:

- **User**  
    Stores authentication data and user profile information, including whether the user is a premium user.
    
- **University**  
    Represents an institution, including fields like name, city, country, language(s) of instruction, mobility/public transport options, facilities and contact information.
    
- **Course**  
    Linked to a university, contains information such as name, area of study, syllabus, fees, duration, admission requirements, and career prospects.
    
- **Review**  
    Stores student feedback about a university, associated with both a user and a university.
    
- **Favorite**  
    Links a user to universities or courses that they have saved for quick access.
    
- **Taxonomies**  
    Tables to normalise values such as study areas, countries, languages and possibly sectors, which makes filters more maintainable.
    

These entities are stored in PostgreSQL with proper relationships (for example, a one to many relationship between university and course, and between university and review).

---

## 6. **Visual Identity and UI Design**

The visual identity of **Lernia** aims to communicate **trust, clarity and modernity**. The design uses:

- A **soft, neutral base palette** for backgrounds and surfaces
    
- A **vibrant accent colour** to highlight important actions such as primary buttons and links
    
- A clean typography system focused on readability and hierarchy
    

### **Colour Palette**

<img width="551" height="247" alt="Paleta de cores" src="https://github.com/user-attachments/assets/12b4f9bd-8ba6-4d45-8404-1f7293effb29" />

The colours are used consistently across the app to:

- Distinguish primary actions from secondary ones
    
- Separate content sections
    
- Provide sufficient contrast for accessibility
    

### **Logo**

The **Lernia logo** is built on a minimal sans serif typeface with rounded hints, reflecting accessibility and friendliness while remaining professional.

<img width="500" height="500" alt="1" src="https://github.com/user-attachments/assets/394ede52-e6de-4285-9bbe-151f23283c36" /> <img width="500" height="500" alt="2" src="https://github.com/user-attachments/assets/cf4b7695-516f-4b6b-8409-07092203cbd8" />

---

## 7. **Core UI Mockups**

The main user interfaces were designed in **Figma** before implementation. This allowed the team to align on layout, user flows and interactions.

### 7.1 **Login Page**

<img width="358" height="253" alt="image" src="https://github.com/user-attachments/assets/9f8a0afa-d328-478b-bd52-74ba3d5588de" />

Key elements:

- Email or username field
    
- Password field with visibility toggle
    
- Login button
    
- Link to registration and password recovery
    
- Option for guest mode in future iterations
    

The layout is intentionally simple to reduce friction for first time users.

---

### 7.2 **Register Page**

<img width="709" height="500" alt="image" src="https://github.com/user-attachments/assets/b4746da7-b4e0-497f-82a3-af824606888b" />

Key elements:

- Fields for basic user data (name, email, password)
    
- Validation messages for invalid input
    
- Direct link back to the login page
    

The registration flow is kept straightforward to encourage onboarding while still enforcing data validity.

---

### 7.3 **Home / Search Page**

<img width="285" height="783" alt="image" src="https://github.com/user-attachments/assets/4e76478d-f691-4ddb-8a6c-b8af358cf955" />

This page is the starting point for exploration and includes:

- A search bar to find universities or courses
    
- Filters for country, cost of living, language and mobility
    
- A list or grid of universities and courses that match the selected filters
    

It directly supports several key user stories such as searching, filtering, and exploring the catalogue.

---

### 7.4 **University Page**

<img width="363" height="493" alt="image" src="https://github.com/user-attachments/assets/786a5038-3ba5-48f5-a1ae-b47857c89ddb" />

The university detail page aggregates:

- General information (name, location, description)
    
- Contact details
    
- Facilities and campus characteristics
    
- List of available courses
    
- Scholarships and, in future iterations, student reviews
    

This page is central to helping students understand the context of each institution.

---

### 7.5 **Course Page**

<img width="361" height="490" alt="image" src="https://github.com/user-attachments/assets/0f6b5dbf-28ef-4f70-9d25-b6c06c507686" />

The course page provides:

- Course name, area and level
    
- Duration and start dates
    
- Tuition fees and financial information
    
- Admission requirements
    
- Career prospects
    

It is tightly linked to the user stories regarding course exploration, understanding eligibility, and financial planning.

---

## 8. **Navigation and User Flow**

At a high level, the main navigation flows are:

1. **Unauthenticated user**
    
    - Enters on home / search
        
    - Can search for universities and courses
        
    - Can open university and course pages
        
    - Invited to register or log in to save favorites and write reviews
        
2. **Authenticated user**
    
    - Same flows as above, plus:
        
    - Save universities and courses as favorites
        
    - Manage favorites from the profile area
        
    - Write, edit and delete reviews
        
3. **Administrator**
    
    - Access a dedicated area (admin dashboard)
        
    - Manage universities, courses, and taxonomies
        
    - Moderate reviews
        

This flow ensures that the **system design supports the behaviour described in the User Stories**, while keeping the UI simple and predictable.

# **9. Component Architecture Diagram**

<img width="744" height="117" alt="image" src="https://github.com/user-attachments/assets/4036e23e-1ae9-4325-b19e-af4e879dd479" />


# **10. Sequence Flow Example (Login Flow)**


<img width="726" height="547" alt="image" src="https://github.com/user-attachments/assets/24abd17c-3034-41d7-ab4f-b0580304c9d4" />
