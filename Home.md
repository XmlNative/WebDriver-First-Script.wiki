# Welcome to the WebDriver-First-Script wiki!

The WebDriver Scripting project is about creating and using a Scripting Language for GUI Testing based on XML.
The purpose of this repository is to set up and then confirm that the required products are working correctly.

##  Required Products

The WebDriver Scripting project requires:
* A Recent Version of Visual Studio (Community edition or above)
* ASP.NET MVC Application Using Entity Framework Code First
* Contents of this Repository

## Installation Instructions

* Download and Install 'Visual Studio 2015 Community edition' (free).

https://www.visualstudio.com/vs/visual-studio-express/

* Download 'ASP.NET MVC Application Using Entity Framework Code First'

https://code.msdn.microsoft.com/ASPNET-MVC-Application-b01a9fe8

* Follow the 'Getting Started' Instructions

If you are using Visual Studio 2015, remember to change the connection string in the Web.config file so that the SQL Server instance name is MSSQLLocalDB instead of v11.0.

`<connectionStrings>`
   `<add name="SchoolContext" connectionString="Data Source=(LocalDb)\v11.0;Initial Catalog=ContosoUniversity2;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />`
`</connectionStrings>`

* Follow the 'Running the Sample' Instructions

Confirm that the ContosoUniversity Web Page appears.

* Download (GIT) the source code for this repository

Find 'Clone this wiki' on this page.

* Initiate a new instance of Visual Studio and Open Project 'WebDrvNavApp.sln'

* Start the application (F5)

* Confirm that the WebDrv Script window appears








