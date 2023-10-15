**Software Requirements Specifications – IE Bank**

Contents:

1. _Introduction_
2. _Constrains_
3. _General System Description_
  1. _System_
  2. _System Architecture design_
  3. _Release strategy & environments design_
4. _Functional requirements_
5. _Interface requirements_
6. _Non-functional requirements_
  1. _System maintenance and support_
7. _Software modelling_
  1. _Use Case and Sequential model_
  2. _Class model_
  3. _Database modelling_
8. _Software Quality Assurance (SQA) requirements_
  1. _Test plan_

1. _ **Introduction** _

The following document contains the Software Requirements and Specifications for the project: " **IE Bank"** , requested by _IE Bank Corp._ Given the already developed bank account management system of the corporation, we have been instructed to develop new features and deploy the web application to a new User Acceptance Testing (UAT) environment.

1. _ **Constraints** _

Regarding the constraints of this project, they are the following:

- Microsoft Azure cloud services
- Flask for the backend development
- Vue.js for the frontend development
- GitHub Workflows for CI/CD

1. _ **General System Description** _
  1. _System_

The back end of the application is running using the Flask framework in python. It incorporates the use of pytest for unit and functional tests and uses GitHub Workflows in order to deploy the application to Azure and facilitate CI/CD.

The front end of the application is using Vue.js and also uses GitHub workflows in order to deploy the front end to Azure and facilitate CI/CD.

The infrastructure of the application is deployed using the concept of infrastructure as code. For deployment to Azure, bicep files are employed to facilitate the use of this concept. They are used in combination with GitHub Workflows to deploy the required resources to azure and allow for CI/CD.

  1. _System Architecture design_

According to the new request from the IT directors, a major change was made. Previously, the application was only deployed to a single environment: the development environment. Now, this has been changed so that we have a new UAT environment and the existing Development one.

To do this, new resources had to be deployed to Azure. The development environment consisted of the following:

1. Azure Database Server
2. Azure Database
3. Azure App Service Plan
4. Azure App Service (x2)

The UAT environment will consist of the same resources but in parallel so that the use of one does not interfere with the other. There is a new addition to both the development and UAT environment. An Azure Monitor and Application Insights will be deployed for the Maintenance of the application. Each one of these will be linked to their respective environments and will log and report issues of the applications. The final use of resources are the following:

**Dev:**

1. Azure Database Server
2. Azure Database
3. Azure App Service Plan
4. Azure App Service (x2)
5. Azure Monitor
6. Application Insights

**UAT:**

1. Azure Database Server
2. Azure Database
3. Azure App Service Plan
4. Azure App Service (x2)
5. Azure Monitor
6. Application Insights

giving a total of 12 resource in Azure.

  1. _Release strategy & environments design_

Regarding the release strategy and the design of the environments, it has been implemented in such a way that the 'main' branch of the front end or the back end are the branch that contain the code to be deployed to UAT. This is done by implementing the use of GitHub Workflows and restricting certain jobs in the workflow from running depending on which branch has code being pushed or has had pull request approved. For this application, it works using the following logic:

1. If the main branch has code being pushed or has had a pull request approved, its code will be deployed to the UAT environment.
2. If any other branch other than main has had code being pushed or has had a pull request approved, its code will be deployed to the Development environment.

1. _ **Functional Requirements** _

According to the IT directors instructions, the functional requirements are the following:

- The user must be able to arrive at a home page when first accessing the application.
- The user must be able to see all of the accounts he has created.
- The user must be able to create an account.
- When creating an account, the user must be able to choose its name, currency, and country.
- After creating an account, the user must be able to see a success message in the account menu.
- The user must be able to delete an account.
- The user must be able to edit the name and country of an account.

1. _ **Interface Requirements** _

The application consists of 2 main user interfaces:

1. Home Page
  1. This is the landing page for all users that enter to the root path of the application. It will also have a button that redirects the user to the Accounts Menu interface.
2. Accounts Menu
  1. This menu will allow the user to view, edit, create, and delete accounts. It will consist of a table showing the created accounts, where each row will have two buttons: an edit button, and a delete button. Additionally, there will be a button outside of the table that allows the user to create new accounts.

Regarding Application Programming Interfaces (API), the application consists of Create, Remove, Update and Delete (CRUD) APIs to allow the users input to manipulate accounts in the application's database.

1. _ **Non-functional Requirements** _
  1. _System maintenance and support_

With regards to the maintenance of the application, we will use Azure Monitor and Azure Application insights to log potential errors that arise from the use of the application. In addition, an alert will be put in place to inform about possible DDoS attacks.

1. _ **Software modelling** _
  1. _Use Case and Sequential Model_
  2. _Class model_
  3. _Database modelling_
2. _**Software Quality Assurance (SQA) requirements**_

The back end of the application has unit and functional tests implemented that in combination with the configured GitHub Workflow will ensure that the application will only deploy when they are passed. They consist in testing the API routes as well as the database models. The functional tests are the following:

**test\_get\_accounts:** This function tests the /accounts route of the Flask application by sending a GET request to the route and checking that the response status code is 200.

**test\_dummy\_wrong\_path:** This function tests a non-existent route of the Flask application by sending a GET request to a wrong path and checking that the response status code is 404.

**test\_create\_account:** This function tests the /accounts route of the Flask application by sending a POST request to the route with some JSON data and checking that the response status code is 200.

**test\_update\_account:** This function tests the /accounts route of the Flask application by sending a PUT request to the route with some JSON data and checking that the response status code is 200.

**test\_get\_account:** This function tests the /accounts/\<id\> route of the Flask application by sending a GET request to the route and checking that the response status code is 200.

**test\_delete\_account:** This function tests the /accounts/\<id\> route of the Flask application by sending a DELETE request to the route and checking that the response status code is 200.

**test\_root:** This function tests the / route of the Flask application by sending a GET request to the route and checking that the response status code is 200.

**test\_skull:** This function tests the /skull route of the Flask application by sending a GET request to the route and checking that the response status code is 200.

The unit tests are the following:

**test\_create\_account:** This function tests the Account model in the iebank\_api.models module by creating a new Account object and checking that its attributes are defined correctly.

  1. _Test plan_

For UAT, the following test cases plan should be followed:

| **Test Case** | **Module** | **Functionality** | **Description** |
| --- | --- | --- | --- |
| T-001 | Home | View Home Page | Verify that, when the user enters the root path of the application, the home page is shown with a button with the wording "Accounts". |
| T-002 | Home | View Accounts Menu | Verify that, when the user clicks on the "Accounts" button, they are redirected to the "Accounts" menu. |
| T-003 | Accounts | Create an account | Verify that, when the user clicks on the "Create Account" button, the modal "Create a new account" pops up. |
| T-004 | Accounts | Create an account | Verify that all the fields in the modal are editable. |
| T-005 | Accounts | Create an account | Verify that, when the user fills all of the fields and clicks on "Submit", the modal closes and the new account is seen in the "Accounts" |
| T-006 | Accounts | Edit an account | Verify that, when the user clicks on the button "Edit" of a row in the "Accounts" menu, a modal pops up with the fields "Name" and "Country". |
| T-007 | Accounts | Edit an account | Verify that, when the user changes any field and clicks on "Confirm", the table in the Accounts menu reflects the changes made by the user. |
| T-008 | Accounts | Delete an account | Verify that, then the user clicks on the "Delete" button on an account, the account is deleted and removed from the table. |