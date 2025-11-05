# Sprint 3  
[Business Plan](https://github.com/gabriela611/MovilidadEAFIT/wiki/Business-Plan-Scheme) 

# Sprint 3 Code Development  

### Functional Compliance  

During Sprint 3, several new functionalities were implemented to enhance the flexibility and usability of the mobility request management system.  

- **Form Editing:** Users can now modify previously submitted requests, as long as they have not been processed yet. This improves error correction and adaptability in the workflow.  
- **Multiple Managers per Module:** The system now supports the assignment of multiple managers to each module, based on the corresponding SharePoint list values. This allows a more dynamic distribution of responsibilities.  
- **Manager Notification:** An automatic notification system was implemented to inform the corresponding managers when a new request is created or updated, ensuring timely responses.  
- **View My Requests:** A dedicated view was added to allow users to see the requests they have created, along with their current status, improving transparency and user experience.  
- **Role Editing:** Administrators can now edit user roles directly within the application, providing greater flexibility in managing permissions and access control.  

Some user stories related to advanced notification filtering and interface customization remain pending and will be prioritized for future sprints.  

### Technical Development Management  

- Development continued entirely in **PowerApps**, maintaining the integration with **SharePoint** as the main data repository.  
- The notification logic and data visualization features were implemented through Power Automate flows connected to PowerApps.  
- As in previous iterations, **GitHub** was used exclusively as a backup and version control mechanism for exported application files.  
- No *branching* strategy was applied, as the development process remained centralized within PowerApps.  

---

# Functional Testing

## Manual Functional Testing

### General Description

During this sprint, **manual functional tests** were executed to verify the correct operation of the modules and flows associated with user roles within the application.
The main goal was to ensure that the available views, forms, and actions behaved according to the conditions established in the user stories, and that automatic notifications worked according to defined criteria.

### User Stories Covered

The user stories included in this sprint were tested and successfully validated.

### Applied Methodology

**Manual Test Design:**
Specific test cases were defined per user story, covering both main and alternative scenarios.
Each case included steps, input data, expected results, and observations.

**Execution in the development environment (Power Apps + SharePoint + Power Automate):**

- Validation of creation and editing forms for requests.
- Verification of permissions and role-based custom views (Administrator, Assistant, Applicant).
- Testing of the automatic notification flow and verification of email reception.

**Result Logging:**
Each test was documented with evidence and result (Passed / Failed).
Minor errors found were corrected and revalidated within the same sprint.

### Results

All assigned stories achieved a **Passed** result with no critical errors.

| Test ID | Related Story | Description | Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-01** | US4 – Determine visibility and actions by role | Verify that each user type only sees options according to their role. | 1. Log in as Administrator.<br>2. Log in as Assistant.<br>3. Log in as Applicant. | Each user sees only their options. | Correct. | Passed |
| **TC-02** | US5 – Different interface for assistants | Validate that the assistant interface is distinct. | 1. Log in as Assistant.<br>2. Check menu and views. | Assistant interface shows only its module. | Correct. | Passed |
| **TC-03** | US11 – View all requests from my module | Verify that an assistant only sees requests from their module. | 1. Log in as “Insurance” assistant.<br>2. Review requests. | Only “Insurance” module requests are shown. | Correct. | Passed |
| **TC-04** | US15 – Adjust views and permissions by role | Test edit restrictions. | 1. Log in as Applicant.<br>2. Attempt to edit an approved request. | Editing is not allowed. | Correct. | Passed |
| **TC-05** | US24 – Create form | Validate new request registration. | 1. Create a new request.<br>2. Save. | Request is saved correctly. | Correct. | Passed |
| **TC-06** | US24 – Edit existing request | Verify editing while in “Pending” state. | 1. Open pending request.<br>2. Edit and save. | Request updates correctly. | Correct. | Passed |
| **TC-07** | — Edit submitted request | Test editing of a non-approved request. | 1. Open submitted request.<br>2. Edit.<br>3. Save. | Changes saved correctly. | Correct. | Passed |
| **TC-08** | — Differentiate assistant by module | Validate automatic assistant assignment. | 1. Create “Visiting Professor” request.<br>2. Check sent email. | Email is sent to the correct module assistant. | Correct. | Passed |
| **TC-09** | — “My Requests” view | Verify that the user only sees their own requests. | 1. Log in as Applicant.<br>2. Review view. | Only personal requests are visible. | Correct. | Passed |
| **TC-10** | — Alert assistant for new request | Validate notification flow. | 1. Create request.<br>2. Check assistant email. | Email received correctly. | Correct. | Passed |

---

## Software Test Automation Strategy

### Objective

Ensure **consistency, speed, and repeatability** in the validation of critical processes, reducing human errors and improving quality before each deployment.

### Tools Used

- **Power Automate** – execution of automatic validation flows.
- **Power Apps Test Studio** – creation of automated tests over forms.
- **SharePoint Lists** – data validation and integration.

### Automated Test Cases

| Test ID | Description | Context | Test Type | Status |
| --- | --- | --- | --- | --- |
| **AT-01** | Email sending validation | Flow “When a new request is created” | Automated | Implemented |
| **AT-02** | Default status “Pending” | New form | Automated | Implemented |
| **AT-03** | Role-based permissions | Views and request editing | Manual + Automatable | Under analysis |
| **AT-04** | Form creation and editing | Visual field validation | Manual | Not applicable |
| **AT-05** | Data validation in lists | Check empty or inconsistent fields | Automated | Implemented |
| **AT-06** | Approval/rejection flow | Changes in “Status” field | Automated | Implemented |

### Results

- Reduced manual validation time by **40%**.
- Increased reliability in automated notification flows.
- Early detection of list and permission errors.

---

# Usability Test Results

*(Already included and validated according to provided results)*

---

# User Manual

The **User Manual** contains detailed instructions for each role (Administrator, Assistant, and Applicant).

📄 [Access the User Manual (Google Drive)](https://docs.google.com/document/d/17MXDBsZTdP3cnlHZJAKiDUwjQmWkB_uEXh5vXmHtuT0/edit?usp=sharing)

---

# Application Deployment

The application is currently hosted within the institutional **PowerApps (Microsoft 365 EAFIT)** environment, but it has **not yet been officially deployed** to end users.

- **Platform:** PowerApps
- **Data source:** SharePoint Online
- **Access:** limited to development and testing accounts
- **Status:** internal testing phase (not publicly released)
  

In future iterations, the application will be prepared for **official deployment and general sharing** through PowerApps Environment Sharing, allowing controlled access for final users.

---

# Sprint 3 Conclusions

- Key functionalities of the request flow were completed, including form editing, role management, and notifications.
- Functional and automated tests confirmed the system’s stability.
- Usability testing validated the interface’s clarity and ease of use.
- The **usability testing protocol** (which had not been defined during Sprint 2) was formally established in this sprint and is documented on the Sprint 2 page.
- The project continues to move toward its final deployment and documentation phase.