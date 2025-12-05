# **Iteration 2 Report**

## **1. Start of Iteration 2**

<img width="537" height="821" alt="Iteration 2 Start" src="https://github.com/user-attachments/assets/caf3a0d2-149f-44a0-b9b0-536e6f54010b" />

Iteration 2 shifted the team’s focus from foundational setup to **feature expansion, user interface refinement, and deeper backend–frontend integration**.  
The iteration introduced essential functionality such as search, filters, and automated pipelines, while improving structural consistency across the project.

### **1.1 Sprint Goals**

The sprint objectives were defined to support the transition from baseline functionality to a more interactive and data-driven platform:

- Strengthen navigation consistency and refine visual–functional alignment in the frontend.
    
- Increase backend reliability and extend data retrieval capabilities.
    
- Deliver new user-facing features from the Product Backlog.
    
- Prepare the system for upcoming search, filtering, and information-rich workflows.
    

---

# **2. Closing Iteration 2**

## **2.1 Sprint Review**

Iteration 2 delivered substantive improvements across both technical and functional dimensions.  
Key outcomes included enhanced database organisation, CI/CD automation, expanded testing, and new user-facing features such as search and filtering.  
While most tasks were completed successfully, some backend filtering components remained in progress.

### **2.2 Deliverables**

- Written summary of results and deviations
    
- Planned vs. completed comparison
    
- Updated project board snapshots showing progression across the sprint
    

---

# **3. Developed Features Summary**

Iteration 2 resulted in meaningful advancements in functionality, reliability, and maintainability.

## **3.1 Frontend Implementations**

- Introduction of a **Search page**, enabling structured navigation across universities and courses.
    
- Filtering mechanisms allowing users to refine search results.
    
- Expanded acceptance test coverage, running in Firefox to ensure cross-browser reliability.
    
- Full integration with backend REST APIs, enabling dynamic retrieval and display of data.
    

## **3.2 Backend Implementations**

- Improved database schema for clarity, normalisation, and long-term scalability.
    
- CI/CD pipeline configured with Maven builds and automated unit and acceptance tests.
    
- Additional unit tests to validate interactions and improve confidence in service logic.
    

---

# **4. Planned vs. Delivered Work**

<img width="546" height="833" alt="Sprint Comparison" src="https://github.com/user-attachments/assets/7045721d-b24e-4173-8f4b-f3f32284f064" />

Most planned items for this iteration were delivered.  
The only incomplete work concerns the backend implementation of the filtering functionality, which remained in the **In Progress** column at the end of the sprint.

This deviation highlights the increasing complexity of backend data retrieval logic and the need for improved task decomposition in upcoming iterations.

---

# **5. Sprint Retrospective**

The retrospective focused on evaluating process efficiency, technical improvements, and collaboration challenges.

## **5.1 What Went Well**

- **CI/CD pipeline operational**, automating builds and tests and elevating code quality across the repository.
    
- **Seamless backend–frontend integration**, enabling dynamic, data-driven views.
    
- **Database restructuring**, establishing a more coherent and scalable model.
    
- **Enhanced documentation**, improving traceability and consistency across user stories, issues, and wiki content.
    

## **5.2 What Could Be Improved**

- Improve development pacing to avoid end-of-sprint congestion and ensure adequate time for testing.
    
- Break down complex features into **smaller, manageable tasks** to reduce uncertainty and accelerate progress.
    

## **5.3 Challenges**

- CI/CD failures caused by FEUP network constraints and firewall restrictions, which temporarily blocked automated checks.
    
- Coordination difficulties in remote collaboration, particularly under tight deadlines.
    

---

# **6. Improvement Plan for Sprint 3 (SMART Actions)**

The following improvement plan addresses gaps identified in the retrospective and aligns with the MESW/LES assessment criteria.

|Action|Responsible|Deadline|Success Metric|Status|
|---|---|---|---|---|
|Complete backend filter implementation|Gessica|Sprint 3|Filter API operational, tested, and documented|Planned|
|Deploy frontend to Vercel (staging + production)|Entire Team|Sprint 3|Public URLs documented and accessible|Planned|
|Deploy backend to Railway/Render with staging and production|Entire Team|Sprint 3|Two stable environments mirroring develop/main|Planned|

These actions reinforce the team’s commitment to iterative improvement, deployment readiness, and increasing system maturity.

---

# **7. Conclusion**

Iteration 2 strengthened Lernia’s functional depth and technical robustness.  
The team delivered significant enhancements in architecture, automation, UI functionality, and documentation.  
Despite minor deviations, the sprint demonstrated consistent progress and established a strong foundation for the more complex functionality planned for Iteration 3.