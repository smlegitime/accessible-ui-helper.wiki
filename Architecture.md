# Architecture Diagram
![AccUIArchitectureV2 drawio](https://github.com/user-attachments/assets/022c151c-228c-41ef-9251-815647639ecd)

# Architecture Design Pattern
MVC - Model, View, Controller

# Overall Workflow
1. **View (Presentation Layer) - Front End**
* The user inputs a URL that corresponds to the page they want to check for accessibility compliance
2. **Controller (Application Logic) - Back End**
* The URL is processed through the Input Processor and the HTML/CSS data are extracted
* Those data are fed to the accessibility scanner, which checks for accessibility compliance and flags any violations
* The user can choose to download this report and save to disk
* The user can generate a “fixed” version of the webpage that solves the accessibility violations in 2b
* The user can choose to download the HTML/CSS for the “fixed” version of the web page
* (Optional) A session manager will preserve the user’s session history - possibly via cookies
* The scanner and generator will communicate with external APIs to supplement local processing
3. **Model (Data) - Back End**
* The evaluation report for the web page accessibility compliance will follow a set schema, which will be used to update the input data (HTML/CSS)
* A set of default W3C validation rules will be maintained to help create the accessibility evaluation report
* The newly generated page with the accessibility fixes will also follow a base schema
* These updated data will be used to update the user view and render the evaluation report and “fixed” version of the input page.

**Note**: As the application features increase, we envision a _layered architecture_ for some services in the controller where users can specify what accessibility features they would like to integrate with their page which would ideally build on top of one another. 

# High Level Design
![accessible_ui_high_level_design](https://github.com/user-attachments/assets/7ccf7d8f-ad57-4bd7-97a2-36c073556b91)

# Front-End Flow
![front-end-flow](https://github.com/user-attachments/assets/76e2c2ec-c394-4f07-a6f8-6aa18782b2d4)

# Back-End Flow Diagram
![backend-flow](https://github.com/user-attachments/assets/36127731-691c-47f8-be38-530f57a443e7)

