# **System Design**

This section presents the technical and architectural foundations of **Lernia**, demonstrating how the system evolves from the product vision into a coherent, scalable and maintainable software platform. The goal is to articulate **why** specific technologies, structures and flows were chosen, and to show that Lernia is more than a set of isolated screens or endpoints. It is an integrated system shaped by explicit design principles such as separation of concerns, modularity, and long-term extensibility.

---

# **1. Technology Surveys**

The table below summarises the main technologies adopted in Lernia, along with concise justification for their selection.

|Component|Technology|Rationale|
|---|---|---|
|**Frontend**|**Angular**|Offers a mature, strongly structured component model, first-class routing, form handling and TypeScript integration. Well-suited for a multi-page SPA with clear feature boundaries.|
|**Backend**|**Spring Boot (Java)**|Provides production-ready defaults, robust REST support, extensive ecosystem (validation, security, persistence) and alignment with industry practices. Enables clean layering and rapid iteration.|
|**Database**|**PostgreSQL**|Reliable relational engine with strong support for structured data, constraints and transactions. Ideal for modelling academic entities with clear relationships.|
|**Authentication**|**Spring Security + JWT (optional OAuth)**|Ensures secure authentication and future extensibility to external identity providers. JWT offers stateless, scalable session management.|
|**Build Tools**|**Maven** (backend) and **Angular CLI** (frontend)|Standard build and dependency management tools ensuring reproducible builds and straightforward CI/CD integration.|
|**Deployment**|Cloud hosting platforms (e.g. Render, Railway for backend; Vercel or similar for frontend)|Suitable for rapid deployments, environment isolation (staging/production) and simplified demonstrations for stakeholders.|

The stack balances **ecosystem maturity**, **learning value**, **team experience** and **realistic deployment needs**, making it appropriate for both academic evaluation and potential real-world usage.

---

# **2. High-Level Architecture**

Lernia adopts a **client–server architecture** with a strict separation between presentation, business logic and data. The system consists of three core components:

1. **Angular Frontend**  
    A single-page web application responsible for user interaction, navigation, and rendering of dynamic data.
    
2. **Spring Boot Backend (REST API)**  
    Contains business rules, authentication, course filtering logic and all domain-level processing.
    
3. **PostgreSQL Database**  
    Stores persistent data including users, universities, courses, reviews and taxonomies.
    

This architecture promotes independent evolution of each layer, supports horizontal scaling on the backend, and allows the API to be reused by other clients (mobile apps, admin tools, etc.).

---

# **3. Frontend Architecture (Angular)**

The frontend is designed according to Angular’s modular and component-centric philosophy, focusing on maintainability and clarity.

### **3.1 Component Structure**

Each major user-facing area maps to a dedicated component or feature module:

- Login
    
- Registration
    
- Explore/Search
    
- University details
    
- Course details
    
- User profile
    
- Favorites management
    

Subcomponents break down complex views into reusable UI parts (e.g. course cards, university cards, filter panels).

### **3.2 Routing**

The Angular Router exposes clean, semantic navigation paths:

- `/login`
    
- `/register`
    
- `/explore`
    
- `/universities/:id`
    
- `/courses/:id`
    
- `/profile`
    

Deep links allow users to bookmark or directly access specific course/university pages without navigating through the homepage.

### **3.3 Services and Data Access**

A thin service layer encapsulates communication with the backend:

- `AuthService`
    
- `UniversityService`
    
- `CourseService`
    
- `FavoritesService`
    

These services handle HTTP requests, error handling and data transformation, allowing components to remain focused on presentation logic.

### **3.4 Forms and Validation**

Reactive Forms provide:

- Field-level validation
    
- Real-time error messages
    
- Clean separation between UI and form logic
    

This supports robustness in critical flows such as login and registration.

---

# **4. Backend Architecture (Spring Boot)**

The backend follows a classic **layered architecture**, each layer having a clear responsibility and contract.

### **4.1 Controller Layer**

Defines the public REST API. Examples:

- `POST /auth/register`
    
- `POST /auth/login`
    
- `GET /universities/{id}`
    
- `GET /courses/{id}`
    
- `POST /favorites/universities`
    

Controllers validate incoming requests, send them to the service layer, and return DTOs to the frontend.

### **4.2 Service Layer**

Implements core business logic, including:

- Registration logic and credential validation
    
- JWT token generation and authentication flows
    
- Filtering universities/courses by cost of living, country, language or mobility
    
- Favorites management
    
- Review creation and moderation
    
- Enforcement of premium restrictions
    

This layer ensures the domain rules are centralised and testable.

### **4.3 Repository Layer**

Uses Spring Data JPA to manage database access. Repositories expose expressive query methods while keeping domain models clean.

Key entities include:

- `User`
    
- `University`
    
- `Course`
    
- `Review`
    
- `Favorite`
    
- Taxonomy tables (countries, languages, study areas)
    

### **4.4 Security**

Spring Security integrates with JWT to enforce:

- Authentication for private endpoints
    
- Role-based access control (users vs admin)
    
- Stateless request handling suitable for distributed deployments
    

---

# **5. Data and Persistence Layer**

The domain is structured around interconnected academic entities.

### **5.1 Users**

Contains:

- Credentials
    
- Profile data
    
- Premium status
    
- Links to favorites and user-generated reviews
    

### **5.2 Universities**

Modelled with attributes such as:

- Name, city, country
    
- Languages of instruction
    
- Facilities and transport options
    
- Contact details
    
- Relation to courses and reviews
    

### **5.3 Courses**

Each course links to one university and includes:

- Study area and level
    
- Duration
    
- Tuition fees
    
- Admission requirements
    
- Start dates
    
- Career prospects
    

### **5.4 Reviews**

Students can write qualitative feedback associated with:

- A university
    
- A user
    

This enables rich insights and community-driven content.

### **5.5 Favorites**

A simple relational link between users and the entities they wish to keep for quick access.

### **5.6 Taxonomies**

Normalised reference tables support maintainable filtering:

- Countries
    
- Languages
    
- Areas of study
    
- Education levels
    

This structure avoids duplication and supports future internationalisation.

---

# **6. Navigation and User Flow**

The platform supports three main user profiles, each with specific interaction paths.

### **6.1 Unauthenticated Users**

- Enter through the Explore/Search page
    
- Browse universities and courses
    
- View basic information on detail pages
    
- Encouraged to register in order to access personalization features
    

### **6.2 Authenticated Users**

In addition to public features, they can:

- Save favorites (universities and courses)
    
- Manage favorites in their profile
    
- Create, edit and delete reviews
    

### **6.3 Administrators**

Admins access a restricted area where they can:

- Manage universities, courses and taxonomies
    
- Moderate user-submitted reviews
    
- Oversee platform content quality
    

These flows ensure alignment with all defined User Stories and maintain a coherent experience across different user roles.

---

# **7. Component Architecture Diagram**

<img width="744" height="117" alt="image" src="https://github.com/user-attachments/assets/4036e23e-1ae9-4325-b19e-af4e879dd479" />


# **8. Sequence Flow Example (Login Flow)**


<img width="726" height="547" alt="image" src="https://github.com/user-attachments/assets/24abd17c-3034-41d7-ab4f-b0580304c9d4" />

