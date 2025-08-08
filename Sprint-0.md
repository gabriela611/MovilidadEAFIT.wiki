# 1. Project Overview

## Problem Description and Software Solution

At the EAFIT School and campus, there is an underreporting of internal mobility due to the lack of effective management and data collection. This leads to data loss, additional processes to search for information, and extra work that complicates the mobility managers’ tasks.

To address this issue, the development of software is proposed to collect data from various sources and automate tedious and repetitive processes. This will improve the user experience and provide timely and accurate responses to the Ministry of Education.

## Project Members and Roles

| Name                  | Email                   | Role              |
| ----------------------| ------------------------|-------------------|
| Gabriela Sanabria     | gsanabriag@eafit.edu.co | Tester            |
| Gabriela Martínez     | glmartinem@eafit.edu.co | Frontend Developer|
| Jaider España         | jespanap@eafit.edu.co   | Backend Developer |
| Samuel Aristizabal    | saristizaa@eafit.edu.co | Scrum Master      |


## Target Audience and Context

The main users we expect to have are divided into three different roles within the system: User, Assistant, and Administrator.

- The **User** category includes students, professors, visitors, and university administrative staff.
- The **Assistant** role is composed of individuals in charge of managing departures, capable of modifying specific values, approving or rejecting departure requests, and generating reports with the collected information.
- Finally, the **Administrator** role has the ability to manage all other roles (editing, creating, deleting, among others) and generate reports for each module (Field Trips, Business Visits, among others) as well as combined reports for all of them.  

### Context Diagram

![diagarma](https://github.com/user-attachments/assets/752d6d87-8d05-4fa0-bde2-215ee2959166)


## Interaction Process Description 

### Flowcharts by User Type

***Administrator Flowchart***

![flujoAdmin](https://github.com/user-attachments/assets/c6d077ef-13b4-4bee-af00-1c71de4c7e3a)

***Assistant Flowchart***

![flujoAsistente](https://github.com/user-attachments/assets/b2ec9a6e-172b-49c3-a583-56cfa505da4a)

***Assistant Flowchart***

![flujoUser](https://github.com/user-attachments/assets/e81a3c60-6db5-4fd7-8eac-ede79373d264)


###  Glossary of Terms  

Identify and include definitions of concepts, terms, or expressions specific to the problem.

- **Mobility:** Refers to any person entering or leaving the university campus who does not belong to it, regardless of the reason for their visit.
- **Field Trip:** An off-campus trip conducted by students for educational purposes to locations such as municipalities, urban areas, or rural areas.
- **Business Visit:** An off-campus trip conducted by students for educational purposes to business or industrial locations.

---

#  2. Determining Requirements

## Functional Requirements  

For the development of the Requirements Elicitation, we used semi-structured interviews, analysis of current documents, and collaborative validation. These were carried out through in-person and virtual meetings with the client, allowing us to identify the main functionalities needed for the project.  

| Activity | Applied Technique | Date | Participants |
| --- | --- | --- | --- |
| First Meeting | Semi-structured Interview | [07/24/2025] | Lina, Kelly, team |
| Second Meeting | On-site review of the problem and document analysis | [07/31/2025] | Lina, Kelly, team |
| Third Meeting | Collaborative Validation and semi-structured interview | [08/05/2025] | Lina, Kelly, team |


### Evidence:  

Meeting 1:  

![reu1](https://github.com/user-attachments/assets/d7bf9f21-8480-4725-85ca-366eaaa1f6d8)

[Link to recording](https://teams.microsoft.com/l/meetingrecap?driveId=b%21n2_F_4lZaUmuY9C4RkZ-dIARhFbuXKhArJHAoxY8On51xmUH5517RrqH0m2zdimn&driveItemId=01GIIJAU2W255RGDBRINGY7RAT2AZZAR5C&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fkaduquem_eafit_edu_co%2FEVbXexMMMUNNj8QT0DOQR6IBffZI2sFNDmG9pEKRbtdYlg&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2Fpersonal%2Fkaduquem_eafit_edu_co%2FDocuments%2FGrabaciones%2FReporte%2520movilidad-20250724_103241-Grabaci%25C3%25B3n%2520de%2520la%2520reuni%25C3%25B3n.mp4%3Fweb%3D1&iCalUid=040000008200E00074C5B7101A82E0080000000010898849CEF7DB0100000000000000001000000093C4692AE0ABB5498DA657055F8D27B8&threadId=19%3Ameeting_NTcwMTVlOTMtZjA4Yy00ODE1LTk5ZDAtN2VjNjM4MWU3MDVi%40thread.v2&organizerId=89d6e2bc-2001-4bd1-b241-1c4c3d24d6b8&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=f0d9c98c-0d05-4cab-b007-4a7e5be7bdcb&threadType=Meeting&meetingType=Scheduled&subType=RecapSharingLink_RecapCore)

Meeting 2:

![evidenciaReu2-1](https://github.com/user-attachments/assets/91005270-d3c0-4c65-b0bb-bdebca91576b)

![evidenciaReu2-2](https://github.com/user-attachments/assets/d22f4334-2193-4c9b-9bf9-99ffb3839dc6)

Meeting 3:

![pupupu3](https://github.com/user-attachments/assets/1ec499ac-08c2-4094-bd7c-9af84e09f49b)

**The main functional requirements identified were:**  

1. Automatic notifications to the assistant or person in charge when a request is submitted or in case of relevant changes to an existing request.  
2. Role management and differentiated views, where each role has specific views and functionalities according to its permission level.  
3. Request categories and statuses, allowing multiple categories in a single request and predefined statuses such as "Pending," "Approved," "Canceled," among others.  
4. Intelligent and pre-filled forms with auto-completion from the institutional database.  
5. Editing restrictions based on permissions, where certain fields are editable only by users with higher privileges (e.g., costs for travel requests).  
6. Information privacy, ensuring that users can only see their own personal information and that of lower-ranked users. Only assistants and administrators can access reports.  
7. Dynamic reporting and export, allowing reports for a semester (partial or complete) and export in Excel format.  
8. Multi-module management, enabling multiple managers assigned to one or more modules.  

## Background Research  

1. **EPIK Platform (student view):** This platform provides a clear and easy-to-understand view of each module with which the student can interact, which is important for generating requests. The Epik application is mainly focused on academic and administrative processes, while the proposed system is intended for mobility processes.  

*URL:* [Epik](https://servicios.eafit.edu.co/psc/EACS92PD/EMPLOYEE/SA/c/NUI_FRAMEWORK.PT_LANDINGPAGE.GBL) (Para ingresar es necesario contar con una cuenta educativa)

![epico](https://github.com/user-attachments/assets/a0ab9f1d-89ee-4f8a-b8f9-cea1cbb4c8c8)

2. **EAFIT Main Website:** This website provides easy access to quality-of-life functions for certain users, such as the accessibility or language menu, as well as search methods related to the institution. It differs in that it is publicly accessible, unlike the specialized mobility platform for the EAFIT community.  

*URL:* [Página Principal Eafit](https://www.eafit.edu.co/#4257225834-2344630042)

![Eafi](https://github.com/user-attachments/assets/8902a58e-9a88-4d4e-9b0f-1c075933dee6)

3. **PowerApps Applications:** This page provides a menu that clearly and concisely displays the developed applications. In contrast, the proposed application aims to have a similar menu style, but for displaying and interacting with mobility-related applications, rather than developed applications in general.  

*URL:* [PowerApps](https://make.powerapps.com/environments/Default-99f7b55e-9cbe-467b-8143-919782918afb/apps) (es necesario contar con una cuenta de Microsoft para acceder).

![popowerapps](https://github.com/user-attachments/assets/639eca10-bfc3-4d31-ae5d-14c8d683bfdd)

---

# 3. User Story Mapping and Product Backlog  

## Story Mapping  

![mamapa](https://github.com/user-attachments/assets/4fb740fb-c0fa-464c-8038-9ec576a49b1e)


You can view the Miro board in more detail [here](https://miro.com/welcomeonboard/VndhdVV1Y2VYbjNiNkJQelliaHFhL1RhenRhTHcwQkcrM3E1eCthZFNuSkhGK2dabHk4cUlSQUR6bUR4amJELzBYaFRlcVE2T2g0MkZTdStWKzBocjFmRmV2ckJ4aHJrc3FSZEIvSFI1OEFxNlVUR3RFV2pqQzZCbjZZWlo1VjV3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=485786913091).

##  Backlog  

![bacologo](https://github.com/user-attachments/assets/9e9e28d3-f319-47b8-b4ec-81242c65e850)

Link to the [backlog](https://github.com/users/gabriela611/projects/3).

##  Sprint 1 Planning  

For Sprint 1, the goal is to have a functional MVP that allows users to create departure requests, manage them, and notify the most important changes to the stakeholders involved.  

| ID  | User Story | Responsible |
| --- | ---------- | ----------- |
| H3  | As a user, I want to be able to select multiple categories in a single request to better describe the purpose of my departure. | Gabriela Martínez |
| H6  | As a manager, I want to change the status of a request (pending, approved, canceled) to organize its approval process. | Jaider España |
| H7  | As an assistant, I want to receive an alert every time a user submits a request so that I can act promptly. | Samuel Aristizabal |
| H8  | As a user, I want some fields to be filled automatically to save time and avoid errors. | Gabriela Sanabria |
| H9  | As a user, I want the option to modify an already submitted request in case I need to correct something. | Gabriela Martínez |
| H16 | As a user, I want to be able to cancel a departure request before it is approved to avoid processing it by mistake. | Jaider España |
| H18 | As a user, I want to receive a notification when my request has been approved or rejected so I know its status. | Samuel Aristizabal |

More details will include the list of tasks to be completed, acceptance criteria, effort estimation, and the person responsible for each one.  

**User Story H3**  
* Tasks:  
  - Design the multiple-selection field in the form.  
  - Update the data model to allow multiple categories.  
  - Validate input and save it to the database.  
* Acceptance Criteria:  
  - The user can select more than one category.  
  - Categories are correctly linked to the request.  
  - This is reflected in the request detail view.  
* Estimated Effort: 3 Points.  
* Responsible: Gabriela Martínez.  

**User Story H6**  
* Tasks:  
  - Create a status selector in the Assistant's view.  
  - Implement backend logic for changing status.  
  - Validate changes according to the user's role.  
* Acceptance Criteria:  
  - The Assistant can change the status between: pending, approved, canceled.  
  - The change is persistent and visible to the user.  
  - Status change is not allowed if the user does not have permission.  
* Estimated Effort: 5 Points.  
* Responsible: Jaider España. 

**User Story H7**  
* Tasks:  
  - Implement notification or event when submitting a request.  
  - Define the notification method (email, internal message, system notification).  
  - Link the notification to the Assistant responsible for the module.  
* Acceptance Criteria:  
  - The Assistant receives an immediate notification when a user submits a request.  
  - The notification correctly indicates the user's name and the request's module.  
* Estimated Effort: 3 Points.  
* Responsible: Samuel Aristizabal. 

**User Story H8**  
* Tasks:  
  - Connect to the institutional database.  
  - Configure auto-completion for fields such as: email, direct supervisor, department.  
  - Validate functionality across different roles.  
* Acceptance Criteria:  
  - Fields are automatically filled based on the logged-in user.  
  - The user can edit the fields if necessary.  
* Estimated Effort: 5 Points.  
* Responsible: Gabriela Sanabria.  

**User Story H9**  
* Tasks:  
  - Create an edit view for requests.  
  - Validate that a request can only be edited if it has not yet been approved.  
  - Implement logic for updating fields.  
* Acceptance Criteria:  
  - The user can edit a request that is pending.  
  - Changes are saved correctly.  
  - The request history records the changes.  
* Estimated Effort: 3 Points.  
* Responsible: Gabriela Martínez.  

**User Story H16**  
* Tasks:  
  - Add "Cancel request" button in the submitted requests view.  
  - Validate that it is only enabled if the request is in "Pending" status.  
  - Implement backend logic to change status to "Canceled".  
  - Notify the Assistant in charge about the request cancellation.  
* Acceptance Criteria:  
  - The cancel button appears only when the request is pending.  
  - On cancellation, the status changes correctly and is saved in the database.  
  - The Assistant is notified of the cancellation.  
  - The user cannot modify or reactivate the canceled request.  
* Estimated Effort: 3 Points.  
* Responsible: Samuel Aristizabal.  

**User Story H18**  
* Tasks:  
  - Detect status changes in the request.  
  - Send a notification to the user involved.  
  - Display a message with the new status and any comments if available.  
* Acceptance Criteria:  
  - The user receives a clear notification when the status changes.  
  - The final status (Approved or Rejected) is indicated.  
* Estimated Effort: 3 Points.  
* Responsible: Jaider España. 

---

#  4. Diseño de la Arquitectura
   
##  Scope

The MVP (Minimum Viable Product) of the EAFIT mobility system will allow users to:
* Register and authenticate on the platform.
* Create campus exit requests with multiple categories.
* Edit or cancel requests that are in a "pending" state.
* For assistants:
  - Review, approve, or reject requests.
  - Receive notifications of new requests.
  - Generate reports.
* For administrators:
  - Manage roles and permissions.
  - Generate consolidated reports.
  - Manage modules and users.

This MVP will focus on basic interactions between users, assistants, and administrators, ensuring data integrity, traceability, and a user-friendly experience.

##  System Dimensions and Non-functional Requirements  
 
The system is expected to meet the following approximate values:
* **Response time:** A maximum response time of 5 seconds.
* **Number of users:** Around 20 daily requests, with high variability depending on events or situations inside or outside the campus.
* **Requests per second:** For page requests, a standard form takes about 5 minutes per user to complete, and a low number of requests per minute is expected.

Regarding non-functional requirements, the following are considered:
* **Security:**
  - No user can exceed the limitations of their role.
  - Unique entry for individuals registered in the School.
  - Security filters (account verification, among others).
  - Platform access will be restricted to active users belonging to the university.
  - Protection logic against unauthorized access attempts to the database.
* **Accessibility:**
  - Option to change languages (at least Spanish and English).

##  Domain Modeling

The entities that will compose our system will be related as follows:

![DiagramaClases](https://github.com/gabriela611/MovilidadEAFIT/blob/697aaeb62239c50cb74d6260f9b27bdf7b9ad94f/assets/class_diagram.jpg)

##  Component Description  

The solution development is based on Excel (where mobility data is stored) and PowerApps (due to an exclusive requirement and because it has worked well for other university apps).

In terms of architecture, the closest model would be a simplified MVC:
- **View:** The screens/interface in PowerApps (not Power Automate)
- **Model:** Data in Excel
- **Controller:** Formulas and logic within PowerApps

Our project requires process automation to handle a high volume of data. For this, our solution will be:
1. Keep Excel as the data source (already implemented).
2. Use PowerApps for the interface and basic logic.
3. Implement Power Automate to:
   - Handle mass records.
   - Automate repetitive processes.
   - Prevent bottlenecks due to high data flow.

## System Component Diagram

The components of our system are divided as follows:

![Diagrama de componentes](https://github.com/gabriela611/MovilidadEAFIT/blob/5fc0b8b017ca057a3af3462d496278d502b24db8/assets/component_diagram.jpg)


---

#  5. Interface Design

## Prototype

[Interactive prototype](https://www.figma.com/proto/tgte524iFfvUGdqKa3wgoT/Untitled?node-id=19-210&p=f&t=PgHL7ATmTUsoq7hW-1&scaling=contain&content-scaling=fixed&page-id=19%3A208) created in Figma and approved by the Product Owner.

## Prototype Testing
Include a session with initial test cases for the application, indicating whether the user has accepted the design and development.
