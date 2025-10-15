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

During Sprint 2, the usability testing protocol was designed and will be executed in **Sprint 3**.  
This protocol aims to evaluate the clarity of the interface, the ease of generating reports, and the overall understanding of the application workflow.  

## Protocol  

| **Aspect** | **Guiding Questions** |
| --- | --- |
| **Tasks** | • Are the tasks clearly written?<br>• Do they represent real goals of the end user? |
| **Hypotheses and Questions** | • Are the hypotheses formulated based on prior design assumptions?<br>• Are the research questions aligned with the tasks?<br>• Are the evaluation criteria measurable (e.g., time, success rate, errors, satisfaction)? |
| **Proposed Metrics** | • Average time to generate a report.<br>• Percentage of users completing the task without assistance.<br>• Satisfaction level (scale 1–5). |  

### Action Plan  
- Define user profiles that will participate in the usability tests.  
- Draft the tasks to be assigned during the test session.  
- Establish evaluation criteria and metrics (e.g., average execution time or success rate).  

---

# Sprint 2 Conclusions  
- The **CSV data export** functionality was completed, partially meeting the sprint objective.  
- The **usability testing plan** was documented and will be executed in the next cycle.  
- The **initial automated testing strategy** was proposed, prioritizing report integrity verification.  
- The backlog was updated with pending Sprint 3 tasks, mainly Excel export and strengthening of automated tests.  
