# **System Design**

This section provides an overview of the system’s design decisions and validation processes, covering the **technology stack**, **user interface mock-ups**, and **acceptance test cases**.  
It aims to ensure that both the **technical architecture** and **user experience** align with the product’s vision and requirements.

---

## **1. Technology Surveys**

The following table summarises the technologies evaluated for the development of the platform.  
Each component was analysed according to usability, scalability, and alignment with the team’s skills.

| **Component** | **Options Considered** | **Selected Technology** | **Justification** |
|----------------|------------------------|--------------------------|-------------------|
| **Frontend** | - | **React** | - |
| **Backend** | - | **Java** | - |
| **Database** | - | **-** | - |
| **Authentication** | - | **-** | - |
| **Hosting / Deployment** | - | **-** | - |

---

## **2. UI Mock-ups**

This subsection presents the **user interface mock-ups** designed to illustrate the core user flows and navigation structure of the platform.  
The mock-ups were created in **Figma** to visualise and refine the system before implementation.

### **Home / Search Page**

**image**

_The homepage allows users to explore universities and courses using various filters such as location, area of study, and tuition fees._

etc, etc...

---

## **3. Acceptance Test Cases**

The **acceptance test cases** validate that the system satisfies the user stories defined during requirements analysis.  
Each test describes a scenario from the user’s perspective and defines clear success criteria.

| **ID** | **User Story** | **Preconditions** | **Steps** | **Expected Result** |
|--------|----------------|-------------------|------------|---------------------|
| ATC-01 | As a user, I want to search for a course so that I can explore study options. | User is on the homepage. | 1. Enter "Engineering" in the search bar.<br>2. Press "Search". | The system displays a list of courses related to “Engineering”. |
| ATC-02 | As a logged-in user, I want to save a course as a favourite so that I can view it later. | User is authenticated. | 1. Open a course details page.<br>2. Click “Add to favourites”. | The course appears in the user’s favourites list. |
| ATC-03 | As a user, I want to filter universities by location so that I can view nearby options. | User is on the search page. | 1. Select the “City” filter.<br>2. Choose “Lisbon”.<br>3. Apply filters. | The platform displays only universities located in Lisbon. |
| ATC-04 | As an admin, I want to edit course information so that the catalog remains accurate. | User is logged in as administrator. | 1. Access admin dashboard.<br>2. Edit course data and save. | The modified information appears correctly in the public catalog. |
| ATC-06 | - | - | - | - |
| ATC-07 | - | - | - | - |
| ATC-08 | - | - | - | - |
| ATC-09 | - | - | - | - |
| ATC-10 | - | - | - | - |


**Outcome:**  
Each acceptance test verifies a distinct functional behaviour of the platform, ensuring traceability between **requirements** and **delivered features**.

---

## **4. Summary**

TO-DO

