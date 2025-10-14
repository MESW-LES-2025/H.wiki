# **Domain Analysis**

This document presents the domain analysis of the project, identifying its main actors, system boundaries, and domain language.  
The analysis establishes a conceptual foundation for understanding how the system operates within its environment and how it supports students in navigating higher education opportunities.  
It serves both as a technical reference and as an interpretative study of the field, outlining the system’s purpose, scope, and relationships between its key entities.

---

## **1. Overview**

The platform is designed to assist students in exploring university courses and institutions in Portugal and abroad.  
It centralises academic information that is often dispersed across multiple sources and organises it through a unified, user-friendly interface.  

Its goal is to support informed decision-making by offering structured data, advanced search capabilities, and personalised recommendations.  
Students can browse programmes, compare universities, and save their favourites, while administrators ensure the accuracy, consistency, and quality of the information displayed.  

The platform aspires to move beyond being a static catalogue.  
It integrates user feedback, intelligent analytics, and personal dashboards to create a more dynamic and interactive experience.  
Ultimately, it aims to reduce uncertainty and provide clarity to those choosing their educational path.

---

## **2. Actors**

<img width="591" height="400" alt="Domain Model Screenshot" src="https://github.com/user-attachments/assets/e4bfd5b6-7826-4314-b678-78cc5acaa367" />

| **Identifier** | **Description** |
|-----------------|-----------------|
| **Unauthenticated User** | A visitor without an account. Can freely browse the catalogue of universities and courses, view details, and apply search filters. Registration or login is required to access personalised features. |
| **Authenticated User** | A registered and logged-in user who can save favourites, create personal lists, and contribute reviews or ratings. |
| **Premium User** | A subscribed user who gains access to exclusive analytical and personalised tools, such as course compatibility tests, career path suggestions, or predictive insights. |
| **Administrator** | A privileged user responsible for maintaining data integrity, moderating content, and managing user accounts and permissions. |
| **OAuth API** | An external service used for secure authentication and registration, such as Google or Microsoft login. |

---

## **3. System Boundaries**

### **Inside the System**

The system encompasses all operations related to managing, displaying, and analysing information about universities and courses.  
Its internal components include:  

- Course and university catalogue (view, search, and filter)  
- User authentication and profile management  
- Favourites, reviews, and personalised recommendations  
- Analytics engine for ranking and suggestions based on user profiles  
- Administrative dashboard for managing content and verifying data  
- Premium feature set for advanced users (predictive analytics, alerts, or visual tools)

### **Outside the System**

Certain processes remain external to the system’s direct control. These include:  

- Formal application procedures handled by universities or national portals  
- Payment systems and institutional communication tools  
- External data repositories or APIs that serve as information sources  

Although these elements may interact with the platform, they are not maintained or governed by it.

---

## **4. Domain Language**

| **Term** | **Definition** |
|-----------|----------------|
| **Course** | A degree programme offered by a university, defined by its duration, academic cycle, and admission requirements. |
| **Institution / University** | An accredited organisation offering higher education programmes. Each institution may manage several campuses and faculties. |
| **Scholarship** | A financial aid opportunity designed to support eligible students, based on merit or socio-economic criteria. |
| **Area of Study** | A category that classifies courses according to academic discipline, such as Engineering, Arts, or Health Sciences. |
| **Admission Requirement** | The academic or procedural conditions a student must meet to enrol in a course. |
| **Campus** | The physical or virtual environment in which an institution delivers its teaching and research activities. |
| **Favourite** | A saved course or university chosen by the user for quick access. |
| **Review** | User-generated feedback or rating concerning a university or course, contributing to collective insight and transparency. |
| **Premium Feature** | A paid functionality offering enhanced experience, such as predictive analysis, advanced filtering, or personalised dashboards. |

---

## **5. Domain Model**

### **Main Entities**

The domain model defines the conceptual structure of the system and the relationships between its core entities.  
Each element represents a distinct component of the higher education environment and contributes to the overall functionality of the platform.

The **User** entity is central to the system. A user may register, authenticate, and perform several actions depending on their assigned role.  
Three main user types are identified: **Student**, **Premium User**, and **Administrator**.  
Students represent the standard user group with access to basic features such as browsing and reviewing universities or courses.  
Premium users extend this functionality by accessing advanced analytical and personalised tools.  
Administrators oversee the platform’s integrity, manage data accuracy, and moderate user activity.

The **University** entity serves as the top-level organisational unit.  
Each university is composed of one or more **Courses**, which represent structured academic programmes available to students.  
Every course is further divided into **Subjects**, and each subject is taught by one or more **Professors**.  
This hierarchy captures the academic composition of higher education institutions and provides the foundation for detailed browsing and comparison features.

Users may interact with these entities by submitting **Reviews**, which serve as qualitative feedback and contribute to community engagement.  
Each review is written by a single user and may refer to a specific university, course, subject, or professor.  
This relationship allows the platform to gather diverse perspectives on teaching quality and institutional experience.

Although not explicitly represented in this diagram, additional conceptual entities such as **Favourite**, **Scholarship**, and **Recommendation** extend the system’s functionality.  
Favourites allow users to bookmark institutions or courses, Scholarships provide information about financial support opportunities, and the Recommendation component analyses user data to suggest academic paths aligned with personal interests.


### **Textual Diagram**
