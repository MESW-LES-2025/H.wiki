# **Domain Analysis**

This document describes the domain analysis of the project, identifying its main actors, system boundaries, and domain language.

---

## **1. Overview**

The platform aims to help students explore **university courses and institutions** in Portugal and abroad.  
It provides detailed information, filtering options, and personalized recommendations to assist students in making informed study choices.  
Users can browse, compare, and save favorite universities and courses, while administrators ensure data accuracy and content moderation.

---

## **2. Actors**

<img width="591" height="400" alt="Screenshot from 2025-10-13 12-54-38" src="https://github.com/user-attachments/assets/e4bfd5b6-7826-4314-b678-78cc5acaa367" />


| **Identifier** | **Description** |
|-----------------|-----------------|
| **Visitor** | Non-registered user. Can browse the catalog of universities and courses, view details, and use filters. Can create an account or log in to access more features. |
| **Registered User** | Authenticated user (via email, Google, or Microsoft). Can save favorites, manage personal lists, and (in future versions) leave reviews or ratings. |
| **Premium User** | Registered user with a paid plan. Has access to advanced features such as ??? TBD |
| **Administrator** | User responsible for maintaining data consistency, moderating content, and managing user accounts and permissions. |
| **OAuth API** | External service used to authenticate users securely (Google/Microsoft login). |

---

## **3. System Boundaries**

### **Inside the System**
- Course and university catalog (view, search, filter)
- User authentication and profile management
- Favorites list and reviews
- Analytics and recommendations based on student's background
- Admin dashboard for data management

### **Outside the System**
- TBD

---

## **4. Domain Language**

| **Term** | **Definition** |
|-----------|----------------|
| **Course** | A degree program offered by a university, defined by cycle, duration, and admission requirements. |
| **Institution / University** | The organization offering one or more courses. |
| **Scholarship** | Financial aid opportunity available for certain students. |
| **Area of Study** | Category that classifies courses by scientific domain (e.g., Engineering, Arts, Health). |
| **Admission Requirement** | Exams, grades, or criteria required to enter a specific course. |
| **Campus** | Physical location of an institution. |
| **Favorite** | A saved course or university for quick access. |
| **Review** | User-generated feedback or rating for a university. |
| **Premium Feature** | Paid functionality, such as ???. |

---

## **5. Domain Model**

### **Main Entities**
- TO DO 

### **Textual Diagram**
