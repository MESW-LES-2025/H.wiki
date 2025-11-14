# **System Design**

This section provides an overview of the system’s design decisions and validation processes, covering the **technology stack**, **user interface mock-ups**, and **acceptance test cases**.  
It aims to ensure that both the **technical architecture** and **user experience** align with the product’s vision and requirements.

---

## **1. Technology Surveys**

The following table summarises the technologies evaluated for the development of the platform.  
Each component was analysed according to usability, scalability, and alignment with the team’s skills.

| **Component** | **Selected Technology** | **Justification** |
|----------------|--------------------------|-------------------|
| **Frontend** | **Angular** | Angular offers a component-based architecture which enables fast, reusable UI development and strong community support, ideal for building dynamic and responsive user interfaces. |
| **Backend** | **Java springboot** | Java is a robust, scalable, and secure language with a mature ecosystem, great for building reliable backend services and handling complex business logic. |
| **Database** | **PostgreSQL** | PostgreSQL is a powerful, open source object-relational database system with over 35 years of active development |
| **Hosting / Deployment**| **-** | Suggestions: Render, Microsoft Azure, Google Cloud, AWS |



---

## **2. UI Mock-ups**

This subsection presents the **user interface mock-ups** designed to illustrate the core user flows and navigation structure of the platform.  
The mock-ups were created in **Figma** to visualise and refine the system before implementation, ensuring a consistent aesthetic aligned with the **Lernia visual identity**.

### **Brand Identity**

The visual identity of **Lernia** was designed to convey **trust, learning, and modernity** through a minimalist and professional aesthetic.  
The interface combines soft neutral tones with a vibrant accent colour that reflects clarity and engagement.

<img width="551" height="247" alt="Paleta de cores" src="https://github.com/user-attachments/assets/12b4f9bd-8ba6-4d45-8404-1f7293effb29" />

#### **Logo**

The **Lernia logo** is based on a clean sans-serif typeface with soft edges, reflecting simplicity and accessibility.  

<img width="500" height="500" alt="1" src="https://github.com/user-attachments/assets/394ede52-e6de-4285-9bbe-151f23283c36" />
<img width="500" height="500" alt="2" src="https://github.com/user-attachments/assets/cf4b7695-516f-4b6b-8409-07092203cbd8" />


### **Login Page**

<img width="358" height="253" alt="image" src="https://github.com/user-attachments/assets/9f8a0afa-d328-478b-bd52-74ba3d5588de" />

### **Register page**

<img width="709" height="500" alt="image" src="https://github.com/user-attachments/assets/b4746da7-b4e0-497f-82a3-af824606888b" />

### **Home / Search Page**

<img width="285" height="783" alt="image" src="https://github.com/user-attachments/assets/4e76478d-f691-4ddb-8a6c-b8af358cf955" />


### **University Page**

<img width="363" height="493" alt="image" src="https://github.com/user-attachments/assets/786a5038-3ba5-48f5-a1ae-b47857c89ddb" />

## **Course Page**

<img width="361" height="490" alt="image" src="https://github.com/user-attachments/assets/0f6b5dbf-28ef-4f70-9d25-b6c06c507686" />


## **3. Acceptance Test Cases**

The **acceptance test cases** validate that the system satisfies the user stories defined during requirements analysis.  
Each test describes a scenario from the user’s perspective and defines clear success criteria.


| **ID** | **User Story** | **Preconditions** | **Steps** | **Expected Result** |
|--------|----------------|-------------------|------------|---------------------|
| ATC-01    | As a user, I want to create an account so that I can have access to my preferences | User on registration page       | 1. Enter valid registration details<br>2. Click register                              | Account created successfully<br>User gains access to preferences                                  |
| ATC-02    | As a user, I want to create an account so that I can have access to my preferences | User on registration page       | 1. Enter invalid registration details<br>2. Click register                              | Error message displayed<br>User remains on registration page|
| ATC-03    | As a user, I want to enter my account so that I can have access to my preferences | User on login page              | 1. Enter valid login credentials<br>2. Click login                                    | User logged in<br>User can access preferences                                                     |
| ATC-04    | As a user, I want to enter my account so that I can have access to my preferences | User on login page              | 1. Enter invalid login credentials<br>2. Click login                                    | Error message displayed<br>User remains on login page                                                     |
| ATC-05   | As a user, I want to recover my account if I forget my password so that I don't lose access | User on login page              | 1. Click "Forgot Password"<br>2. Submit email for recovery                            | Password recovery instructions sent to user                                                     |
| ATC-06   | As a user, I want to edit my profile so that I keep my personal information updated | User logged in, on profile page | 1. Click edit profile<br>2. Update info<br>3. Save changes                            | Profile updated successfully                                                                    |
| ATC-07   | As a logged user, I want to change my password so that my account remains secure | User logged in, on profile/settings page | 1. Access change password<br>2. Enter old and new password<br>3. Save                 | Password changed successfully                                                                   |
| ATC-08 | As a logged user, I want to delete my account so that I can remove my data from the platform | User logged in, on profile/settings page | 1. Click "Delete Account"<br>2. Confirm deletion | Account deleted successfully<br>User data removed from system |
| ATC-09    | As a user, I want to search universities by name so that I can quickly find the one I am looking for | User on Universities page       | 1. Type university name in search bar<br>2. Click search                              | Search results show universities matching name                                                  |
| ATC-10 | As a user, I want to filter universities by location so that I can view nearby options. | User is on the search page. | 1. Select the "City" filter.<br>2. Choose "Lisbon".<br>3. Apply filters. | The platform displays only universities located in Lisbon. |
| ATC-11    | As a user, I want to filter the universities by availability of public transport so that I can see the universities I can commute easily to | User on Universities page       | 1. Select mobility/public transport filter<br>2. Apply filter                         | Universities filtered by public transport availability                                            |
| ATC-12    | As a user, I want to filter universities by language of instruction so that I can study in a language I am comfortable with | User on Universities page       | 1. Select language filter<br>2. Apply filter                                          | Universities filtered by language                                                                |
| ATC-13 | As a user, I want to view detailed university information so that I can learn about the institution | User on Universities page | 1. Click on a university<br>2. View university page | University details displayed including location, facilities, and description |
| ATC-14 | As a user, I want to see contact information for a university so that I can reach out with questions | User on university page | View contact section | University contact information displayed including email, phone, and website |
| ATC-15 | As a user, I want to see campus facilities information so that I can evaluate the university's resources | User on university page | View facilities section | Campus facilities and amenities displayed |
| ATC-16    | As a user, I want to see available scholarships for each university so that I can plan financially | User checking university page   | View scholarships section on university page                                         | Scholarships for the university displayed                                                       |
| ATC-17    | As a user, I want to see the list of available courses for each university so that I can explore my study options | User on university profile page | View courses list section                                                            | List of courses available displayed                                                             |
| ATC-18   | As a logged user, I want to save my favorite universities so that I have direct access to them | User logged in, browsing universities | 1. Click "Save as favorite" button                                                    | University added to favorites                                                                    |
| ATC-19   | As a logged user, I want to manage my list of favorite universities so that I can add or remove them anytime | User logged in, favorites page  | 1. View favorites list<br>2. Add or remove universities                              | Favorites list updated                                                                           |
| ATC-20   | As a logged user, I want to review my university so that other students can have honest opinions about it | User logged in, on university page | 1. Access review section<br>2. Write and submit review                               | Review saved and visible to other users                                                         |
| ATC-21   | As a logged user, I want to see reviews by other students so that I can have honest opinions about the universities | User logged in, on university page | Access reviews section                                                                | Reviews by other students displayed                                                             |
| ATC-22   | As a logged user, I want to edit or delete my reviews so that I can update my opinion if necessary | User logged in, with existing reviews | 1. Select review<br>2. Edit or delete review                                        | Review updated or removed as user required                                                      |
| ATC-23 | As a user, I want to search for a course so that I can explore study options. | User is on the homepage. | 1. Enter "Engineering" in the search bar.<br>2. Press "Search". | The system displays a list of courses related to "Engineering". |
| ATC-24    | As a user, I want to filter the courses by cost of living so that I can filter which results fit my budget | User on Courses page            | 1. Select cost of living filter<br>2. Apply filter                                    | Courses filtered by cost of living                                                                |
| ATC-25    | As a user, I want to filter the courses by country so that I can see the countries I am interested in | User on Courses page            | 1. Select country filter<br>2. Apply filter                                           | Courses filtered by country                                                                       |
| ATC-26 | As a user, I want to view detailed course information so that I can understand the program content | User on Courses page | 1. Click on a course<br>2. View course page | Course details displayed including curriculum, duration, and fees |
| ATC-27   | As a user, I want to see admission requirements for each course so that I can understand eligibility criteria | User viewing course details     | View admission requirements section                                                 | Admission requirements clearly displayed                                                        |
| ATC-28 | As a user, I want to see course tuition fees so that I can plan my budget | User on course page | View fees section | Tuition fees and additional costs displayed |
| ATC-29 | As a user, I want to see course duration and start dates so that I can plan my enrollment timeline | User on course page | View course schedule section | Duration, start dates, and academic calendar displayed |
| ATC-30 | As a user, I want to see career prospects for a course so that I can evaluate future opportunities | User on course page | View career prospects section | Career information and potential job roles displayed |
| ATC-31 | As a logged-in user, I want to save a course as a favourite so that I can view it later. | User is authenticated. | 1. Open a course details page.<br>2. Click "Add to favourites". | The course appears in the user's favourites list. |
| ATC-32   | As a premium user, I want to access predictive analytics (e.g., chances of admission) so that I can make better-informed decisions | Premium user, logged in         | 1. Access analytics section                                                          | Predictive analytics displayed                                                                  |
| ATC-33   | As a premium user, I want to receive personalized course suggestions based on my profile and previous activity | Premium user, logged in         | 1. View recommended courses on dashboard                                            | Personalized course suggestions displayed                                                       |
| ATC-34   | As an administrator, I want to add or edit university information so that the data on the platform stays accurate and up to date | Admin logged in, on admin dashboard | 1. Add or edit university data<br>2. Save changes                                   | University data updated                                                                          |
| ATC-35 | As an admin, I want to edit course information so that the catalog remains accurate. | User is logged in as administrator. | 1. Access admin dashboard.<br>2. Edit course data and save. | The modified information appears correctly in the public catalog. |
| ATC-36   | As an administrator, I want to moderate reviews and remove inappropriate content so that the community maintains a respectful environment | Admin logged in, on reviews moderation page | 1. Select inappropriate reviews<br>2. Remove or approve                               | Inappropriate reviews removed or approved                                                      |



**Outcome:**  
Each acceptance test verifies a distinct functional behaviour of the platform, ensuring traceability between **requirements** and **delivered features**.



