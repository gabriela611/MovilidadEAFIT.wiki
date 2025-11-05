# Sprint 2  
[Business Plan](https://github.com/gabriela611/MovilidadEAFIT/wiki/Business-Plan-Scheme)  

# Sprint 2 Code Development  

### Functional Compliance  
During Sprint 2, the **CSV report generation** feature was implemented, allowing users to export data stored in the system for external analysis.  

- The user stories related to data export were partially implemented, achieving correct generation of CSV files.  
- Excel export remains pending due to technical limitations in PowerApps and has been rescheduled for Sprint 3.  

### Technical Development Management  
- Development was carried out entirely in **PowerApps**, maintaining the connection with **SharePoint** as the data repository.  
- **GitHub** was used solely as a backup and version control repository for exported application files.  
- No *branching* strategy was applied, as the workflow remains centralized within PowerApps.  

---

# Automated Software Testing  

A validation strategy was defined to ensure the quality of new features and the stability of existing ones.  
Although full automated testing has not yet been implemented, the main scenarios and manual test results were documented.  

## Test Coverage  

| **Functionality** | **Test Type** | **Justification** | 
| --- | --- | --- | 
| CSV report generation | Scenario / Integration | The CSV file must contain all valid records without formatting errors. | 
| Field validation before export | Unit | Only complete and valid records should be exported. |
| Export with empty list | Edge Case | No file should be generated; a user message must be displayed. | 
| Special character encoding | Unit | The CSV must preserve accents and special characters. | 

### Evidence of Automated Testing  

During the validation process, automated tests were executed in **Power Automate**, verifying the proper functioning of the flow responsible for generating and storing reports in CSV format.  

#### 1. Execution History  

Displays various flow executions with **successful**, **canceled**, and **failed** results, used to validate different scenarios.  

| Recent Runs | Previous Runs |
| --- | --- |
| ![recent](https://github.com/user-attachments/assets/d91b6371-b53e-40f4-8036-f23ad373e7fc) | ![2weeksago](https://github.com/user-attachments/assets/52996568-adf6-49e1-9b08-47aea2c073b9) |  

#### 2. Automation Flow  

Represents the overall structure of the Power Automate flow, responsible for:  

1. Retrieving items from SharePoint.  
2. Selecting the required fields.  
3. Creating a CSV table.  
4. Automatically generating and saving the file.  

![AutomationFlow](https://github.com/user-attachments/assets/e1cb40c4-92fc-4cdc-b8cd-0121a610d086)  

#### 3. Successful Flow Execution  

Shows a complete run where all actions were successfully executed, confirming that the process works correctly.  

![FullFlow](https://github.com/user-attachments/assets/850cc513-3b26-400e-8b1a-0f42be574528)  

#### 4. Controlled Error Execution  

Demonstrates exception handling during the **“Update a row”** action, where Power Automate displays a *NotFound* error.  
This helped validate the flow’s behavior when encountering missing or modified data.  

![ErrorControl](https://github.com/user-attachments/assets/a60eebbd-1cb9-41e1-ae18-b7edcddf6f6e)  

> *These evidences support the technical validation of the automated flow and the partial fulfillment of the export functionality implemented during Sprint 2.*  

### Improvement Plan  
- Implement automated tests using **Power Automate** or **PowerFx**.  
- Add automatic validations after each PowerApps deployment.  
- Maintain a *coverage* and results record in the GitHub repository.  

---

# Usability Testing Protocol  

## 1. Objective  
Define a formal usability testing protocol for the *Movilidad EAFIT* application, in order to evaluate in the next sprint the ease of use, interface clarity, and efficiency in completing tasks within the request workflow.  
The protocol focuses on analyzing how different user roles (**Administrator**, **Assistant**, and **Requester**) interact with the system and whether they intuitively understand the available actions for each profile.

## 2. Participants  
| **Role** | **Participant Description** | **Expected Quantity** |
| --- | --- | --- |
| Administrator | Responsible for overall management and request validation. | 1 |
| Assistant | Supports request review and report management. | 1 |
| Requester | Creates and reviews their own requests. | 1–2 |

Participants will be selected to represent the main usage scenarios of the application.

## 3. Procedure  

### 3.1. Test Environment  
Tests will be conducted directly in the **Power Apps** environment, connected to **SharePoint** as the data source.  
Each user will access the application with their assigned role, viewing only the features permitted for their profile.

### 3.2. Defined Tasks  
| **Task** | **Description** | **Success Criteria** |
| --- | --- | --- |
| T1 | Create a new request from the form. | The request is saved correctly and appears in the list. |
| T2 | Edit a pending request. | Data is updated without errors or loss of information. |
| T3 | Review the status of personal requests. | The user correctly identifies the status of each request. |
| T4 | View assigned requests (Assistant only). | Records assigned to the role are displayed without permission errors. |
| T5 | Verify restricted access by role. | Users cannot access unauthorized modules. |

## 4. Data Collection Instruments  

- **Direct observation:** record of user performance, response times, and common errors during testing.  
- **Post-test survey:**  
  - How easy was it to find the option you needed?  
  - Was anything confusing in the interface?  
  - Do you think the system responds quickly to your actions?  
- **Structured log:** table summarizing times, errors, and user feedback.

## 5. Proposed Metrics  

| **Metric** | **Description** | **Unit of Measurement** |
| --- | --- | --- |
| Average task time | Average time to complete each task. | Seconds |
| Task success rate | Percentage of users who complete the task without help. | % |
| Detected errors | Number of functional or interaction errors per task. | Count |
| Satisfaction level | User evaluation on a 1–5 scale. | Average |

## 6. Execution Plan (Sprint 3)  
- Select participants and schedule test sessions.  
- Execute the defined tasks in the functional Power Apps environment.  
- Gather observations, metrics, and user feedback.  
- Analyze results and document findings in the Sprint 3 Wiki.

---

# Sprint 2 Conclusions  
- The **CSV data export** functionality was completed, partially meeting the sprint objective.  
- The **usability testing plan** was documented and will be executed in the next cycle.  
- The **initial automated testing strategy** was proposed, prioritizing report integrity verification.  
- The backlog was updated with pending Sprint 3 tasks, mainly Excel export and strengthening of automated tests.  
