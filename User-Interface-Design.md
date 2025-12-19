This section provides a unified, professional description of Lernia’s visual identity, aesthetic decisions and core interface mockups.  
The goal is to present a clear, cohesive and intentional design language that supports usability, trust and long-term scalability.

The design emphasises:

- clarity and readability
    
- consistent component behaviour
    
- modern academic aesthetics
    
- reduced cognitive load
    
- accessibility through colour and typography choices
    

---

# **1. Visual Identity**

Lernia’s visual identity is built around a **clean, contemporary and student-friendly aesthetic**. The tone avoids unnecessary decoration, focusing on functional clarity and confidence. This is essential for users who frequently compare complex academic data.

The identity is defined by:

- a neutral, calm base palette
    
- a vibrant but controlled accent colour
    
- legible typography optimised for long reading
    
- generous spacing and layout structure to avoid cognitive overload
    

---

# **2. Colour Palette**

<img width="551" height="247" alt="Paleta de cores" src="https://github.com/user-attachments/assets/12b4f9bd-8ba6-4d45-8404-1f7293effb29" />

### **Principles**

- The neutral tones form the foundation of all surfaces and content areas.
    
- Accent colours highlight interactive elements such as primary buttons and active filters.
    
- The palette is applied consistently across components to ensure visual coherence.
    
- Contrast ratios follow accessibility best practices, ensuring readable text in all contexts.
    

---

# **3. Logo**

The Lernia logo is based on a minimal sans-serif geometric typeface with rounded characteristics.  
This choice balances **professionalism** with **approachability**, matching Lernia’s positioning as a friendly yet authoritative academic assistant.

<img width="500" height="500" alt="1" src="https://github.com/user-attachments/assets/394ede52-e6de-4285-9bbe-151f23283c36" /> <img width="500" height="500" alt="2" src="https://github.com/user-attachments/assets/cf4b7695-516f-4b6b-8409-07092203cbd8" />

---
# **4. Core UI Mockups**

All interface mockups below were designed in **Figma** and serve as the visual blueprint for Lernia’s implementation.  
Each screen connects directly to specific **User Stories**, ensuring that the visual design supports functional requirements and user needs defined in the project backlog.

---

## **4.1 Login Page**

<img width="709" height="500" src="https://github.com/user-attachments/assets/9f8a0afa-d328-478b-bd52-74ba3d5588de" />

### **Key Characteristics**

- Simple two-field structure (email/username and password).
    
- Password visibility toggle to enhance usability.
    
- Clear call to action and secondary recovery path.
    
- Clean, minimal layout designed for repeated use.
    

### **Related User Stories**

- **[US06 — Sign In](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    
- **[US07 — Recover Password](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    
- **[US08 — Sign In using OAuth API](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    

---

## **4.2 Registration Page**

<img width="709" height="500" src="https://github.com/user-attachments/assets/b4746da7-b4e0-497f-82a3-af824606888b" />

### **Key Characteristics**

- Inputs for essential personal data (name, email, password).
    
- Real-time validation for incorrect input.
    
- Direct link back to Login.
    
- Clean onboarding flow with reduced friction.
    

### **Related User Stories**

- **[US05 — Sign Up](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    
- **[US08 — Sign In using OAuth API** (alternative entry to onboarding)](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    

---

## **4.3 Home Page**

<img width="230" height="490" src="https://github.com/user-attachments/assets/e865cfc4-22b7-4429-81dd-1e8538faed9d" />

### **Key Characteristics**

- Strong hero section explaining Lernia’s mission.
    
- Immediate entry points: Universities, Countries, Scholarships.
    
- A guided “how it works” flow (search → compare → save).
    
- Narrative explaining why Lernia exists.
    

### **Related User Stories**

- **[US04 — View Landing Page](https://github.com/MESW-LES-2025/H/wiki/User-stories#22-unauthenticated-user)**
    
- **[US01 — View About Us Page](https://github.com/MESW-LES-2025/H/wiki/User-stories#21-user)**
    
- **[US13 / US14 / US15 — Browse content (entry points)](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    

---

## **4.4 Explore Page**

<img width="285" height="783" src="https://github.com/user-attachments/assets/4e76478d-f691-4ddb-8a6c-b8af358cf955" />

### **Key Characteristics**

- Prominent search bar for direct exploration.
    
- Filter panel for country, cost of living, language and mobility.
    
- Responsive cards presenting universities or courses.
    
- Structured spacing to support quick scanning.
    

### **Related User Stories**

- **[US13 — View Courses Page](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US14 — View Universities Page](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US20 — Favorites List (saving items from results)](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    

---

## **4.5 University Detail Page**

<img width="363" height="493" src="https://github.com/user-attachments/assets/786a5038-3ba5-48f5-a1ae-b47857c89ddb" />

### **Key Characteristics**

- Header with university name, location and visual identity.
    
- Structured sections for description, facilities, mobility and contact.
    
- List of available programmes.
    
- Optimised reading layout for long-form academic content.
    

### **Related User Stories**

- **[US17 — View University Details](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US19 — Student Reviews](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US20 — Favorites List](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    

---

## **4.6 Course Detail Page**

<img width="361" height="490" src="https://github.com/user-attachments/assets/0f6b5dbf-28ef-4f70-9d25-b6c06c507686" />

### **Key Characteristics**

- Course name, level and study area highlighted in the hero section.
    
- Segmented information: duration, fees, admission requirements, careers.
    
- Clear hierarchy for fast comparison between programmes.
    

### **Related User Stories**

- **[US16 — View Course Details](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US19 — Student Reviews](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US20 — Favorites List](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    

---

## **4.7 About Us Page**

<img width="230" height="490" src="https://github.com/user-attachments/assets/f2b3f4ef-381d-424c-8147-e8aa65fe9123" />

### **Key Characteristics**

- Introductory text explaining Lernia’s purpose.
    
- Mission section focusing on transparency and comparability.
    
- Impact indicators showing early platform scope.
    
- Three value pillars reinforcing clarity and student-driven design.
    
- Team section with simple visual grid.
    

### **Related User Stories**

- **[US01 — View About Us Page](https://github.com/MESW-LES-2025/H/wiki/User-stories#21-user)**
    

---

## **4.8 User Profile Page**

<img width="280" height="490" src="https://github.com/user-attachments/assets/ad1940ba-9ac0-49a0-a9e1-9d8c03cc3199" />

### **Key Characteristics**

- Header with user photo, name and location.
    
- Space for personal information and account preferences.
    
- Tab navigation: Universities, Courses, Countries, etc.
    
- Grid layout showing saved items with favourite toggles.
    

### **Related User Stories**

- **[US09 — View Profile](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US10 — Edit Profile](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US11 — Log Out](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US12 — Delete Account](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
- **[US20 — Favorites List](https://github.com/MESW-LES-2025/H/wiki/User-stories#23-authenticated-user)**
    
---

## **4.9 Users Management Page**

<img width="888" height="484" alt="image" src="https://github.com/user-attachments/assets/77c98783-557b-416d-9c0a-f89fe7521403" />

### **Key Characteristics**

- Existing users list with block feature.
    
### **Related User Stories**

- **[ADM01 - Manage Users](https://github.com/MESW-LES-2025/H/wiki/User-stories#24-administrator)**
    
- **[ADM02 - Reset User Passwords](https://github.com/MESW-LES-2025/H/wiki/User-stories#24-administrator)**
    
---

## **4.10 Universities Management Page**

<img width="886" height="488" alt="image" src="https://github.com/user-attachments/assets/b0ed6cbf-3d89-411f-bec4-84906dcccbe3" />

### **Key Characteristics**

- Existing universities list with edit and delete features.
    
### **Related User Stories**

- **[ADM03 - Manage Universities](https://github.com/MESW-LES-2025/H/wiki/User-stories#24-administrator)**
    
---
## **4.11 Courses Management Page**

<img width="886" height="488" alt="image" src="https://github.com/user-attachments/assets/a68e7c76-3747-4d04-a752-13a459440f42" />

### **Key Characteristics**

- Existing courses list with edit and delete features.
    
### **Related User Stories**

- **[ADM04 - Manage Courses](https://github.com/MESW-LES-2025/H/wiki/User-stories#24-administrator)**
    
---

## **4.12 Reviews Management Page**

<img width="886" height="488" alt="image" src="https://github.com/user-attachments/assets/5f43351c-234f-482b-ac40-8b6c74df3a3c" />

### **Key Characteristics**

- Existing reviews list with delete feature.
    
### **Related User Stories**

- **[ADM06 - Moderate Reviews](https://github.com/MESW-LES-2025/H/wiki/User-stories#24-administrator)**
    
---


# **5. Navigation and Interaction Flow**

The navigation model supports the core behaviours defined across the User Stories.

### **5.1 Unauthenticated Users**

Related User Stories: **US04, US05, US06, US07, US08**

- Enter through the landing (Home) or Explore page.
    
- Browse universities and courses with limited interaction.
    
- Encouraged to log in for personalised actions.
    

### **5.2 Authenticated Users**

Related User Stories: **US09–US20**

- Full access to browsing and filtering.
    
- Save and manage favourites.
    
- Write and read reviews.
    
- View and edit profile.
    
- Explore scholarship opportunities.
    

### **5.3 Administrators**

Related User Stories: **ADM01–ADM05**

- Manage universities, courses and scholarships.
    
- Moderate user-generated content.
    
- Access platform analytics.
    

The navigation architecture is designed to scale naturally as new premium roles or advanced features (PREM01, PREM02) are introduced.

---

# **Related Documentation**

For a complete description of the full User Story catalogue, refer to the documentation:

👉 **User Stories (MESW-LES-2025 / H Wiki)**  
https://github.com/MESW-LES-2025/H/wiki/User-stories
