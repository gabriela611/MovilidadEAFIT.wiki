# Sprint 1

[Business Plan](https://github.com/gabriela611/MovilidadEAFIT/wiki/Esquema-del-plan-de-negocio)   

# Code Development  
Associated deliverable: A minimum viable product (MVP) containing the planned solution features for Sprint 1 in the repository.  

## Sprint 1 Development  

### Functional Compliance  

During Sprint 1, the following main features were implemented:

- **User authentication**, enabling differentiated access according to the role defined in the system.  
- **Request submission through dynamic forms**, which constitute the basis of the mobility workflow.  
- **Connection with SharePoint as a data repository**, replacing Excel files and ensuring greater security and access control.  

Some user stories related to notifications, request editing, and cancellations were not included in this deliverable and will be prioritized for upcoming sprints.  

### Technical Development Management  

- Development was carried out entirely in **PowerApps**, allowing for native integration of institutional authentication and SharePoint connection.  
- At the end of the sprint, the corresponding application files were exported and stored in the project’s GitHub repository as a control and backup mechanism.  
- A GitHub branching strategy was not applied, since the workflow was concentrated in PowerApps.  

---

# Functional Test Case Design

## Test Cases (TC)

The test cases for Sprint 1 were directly derived from the **user stories** prioritized in the backlog.  
Although they were not formally documented in a test management tool, they were manually validated in the **PowerApps** application, ensuring that the implemented features met the defined acceptance criteria.  

### Test Execution and Issues  

- Tests were carried out manually, verifying the expected behavior of each user story.  
- Evidence consisted of direct execution in the application and screenshots.  
- No error reports were logged in GitHub. Minor adjustments detected were resolved immediately during development in PowerApps.  

### HU – TC – Expected Results Connection  

There is traceability between **user stories** and the **test cases** executed.  
This ensures that each user story has at least one associated test case and that the observed results correspond to the functional requirements defined in the backlog.  

---

# Software Quality

## Naming Standards  

The project follows the [Power Apps Canvas App Coding Standards and Guidelines](https://powerapps.microsoft.com/en-us/blog/powerapps-canvas-app-coding-standards-and-guidelines/), adapted to the institutional context. This guarantees **readability, maintainability, and consistency** in development.  

### Defined Rules  

- **Screens:** PascalCase + suffix `Screen`  
  Example: `HomeUserScreen`, `FormProfesorVisitanteScreen`.  

- **Controls:** Prefix by type + descriptive PascalCase  
  - Buttons → `btnAction` → `btnSubmitRequest`, `btnCancel`.  
  - Icons → `icoAction` → `icoBack`, `icoMoreOptions`.  
  - Labels → `lblDescription` → `lblMainTitle`.  
  - Forms → `frmEntity` → `frmVisitingProfessor`.  
  - DataCards → `dcrField` → `dcrEmail`, `dcrPhone`.  
  - Rectangles → `rectDescription` → `rectSeeMore`, `rectExit`.  

- **Variables:** camelCase with scope prefix  
  - Local (`UpdateContext`) → `locVariable`.  
  - Global (`Set`) → `gblVariable`.  

- **Collections:** PascalCase + suffix `Collection`  
  Example: `RequestsCollection`, `UsersCollection`.  

- **Custom functions:** Descriptive PascalCase  
  Example: `ValidateUserPermissions()`, `SendNotificationAlert()`.  

### Current State of the Application  

Some objects still do not comply with the standard and will be progressively adjusted:  

| Current Object | Proposed |
| --- | --- |
| `Home_User` | `HomeUserScreen` |
| `estado soli` | `EstadoSoliScreen` |
| `Form_Profesor_Visitante` | `FormProfesorVisitanteScreen` |
| `ButtonCanvas1` | `btnSubmitRequest` |
| `ButtonCanvas2` | `btnCancel` |
| `Label2_4` | `lblMainTitle` |
| `Rectangle_Salida` | `rectExit` |
| `Rectangle_Prof_Vis` | `rectProfVis` |
| `Profesores_Visitantes_Form` | `frmVisitingProfessors` |
| `Nombre_DataCard1` | `dcrName` |
| `Correo_DataCard1` | `dcrEmail` |

> The action plan is to apply this standard to all objects during the following sprints, ensuring **full consistency** in naming.  

---

## Static Code Analysis  

The team did not formally use static analysis tools during Sprint 1.  
Quality validation was mainly carried out through **manual testing within PowerApps**.  

- **Limitations:**  
  - App Checker or other automatic tools were not configured.  
  - Validations focused on the correct functioning of the implemented screens and forms.  

- **Improvement Plan:**  
  - Incorporate **PowerApps App Checker** in upcoming sprints to reinforce aspects such as performance, accessibility, and best practices.  
  - Document the applied configuration and findings in the Wiki.  

---

# Extras  

➢ The project still does not have a GitHub *branching* strategy, since development was concentrated in PowerApps and the repository was used solely as a storage and backup medium for application files.  

➢ *Have a continuous integration pipeline to automate the quality process. Connect this pipeline with the code repository, and block a pull request merge until the pipeline is “green” and has peer review approval.*  

➢ System security was strengthened through integration with **SharePoint**, which allows access control based on institutional credentials.  
