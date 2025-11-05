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
