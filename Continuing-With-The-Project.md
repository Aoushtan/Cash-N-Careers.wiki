# Things required to get it to work
In addition to what is listed on the Home page, here's a list of more information.

1. Adding the excel connection string and the database connection string.  Each of these have their own page in the Wiki.
2. Connecting to the database or creating a new one.  Information on what is required in the database is listed on the database page.
3. Hosting the application.  You could either run the application locally using the version from the "CashNCareers" folder here on GitHub by running it in Microsoft Visual Studio, or you could host the compiled version through IIS or some other way that Western hosts its websites.

# Future Additions
These are things that can be done to add further functionality to the application and make it good enough to actually host on Western's sites.

## Password Security
Currently, the passwords being stored on the database are not encrypted.  If this gets released, there needs to be a few security measures implemented.

## Multiple Users
The system being used to handle multiple users is very limited and has seen problems even in small scale testing.  Currently I am using a session variable to hold the user's ID and move it throughout the app.  This only works well for one user who does not edit more than one of their previous calculations.  I'm not sure what the best way to go about improving this is.

## Cosmetic Changes
The prototype site we designed is not that great looking.  It could use some CSS work to make it look a lot nicer.  This could also be created in a way that makes it look similar to WMU's other sites.

## Expanding The Scope
In order to make this prototype have all the desired functionality only a few things need to be changed.
### Database Additions
The UserHistory table would need to be expanded with any other values that users can directly input or values that are important to get from the Excel document.  All of the methods that deal with data being read and written to the database would also need to be expanded to hold this new information.  More fields would need to be added to the calc.aspx page and their values would need to be read in the calc.aspx.cs in a fashion similar to the current fields.
### C# Excel Connections
The additional functionality mostly comes from worksheets other than the "Career Comparison" sheet in the CNC.xlsm file.  In order to communicate with these other worksheets, new methods would have to be made that are similar to the ```SendToExcel()``` method that currently deals with these connections.  The line ```Worksheet workSheet = workBook.Sheets["Career Comparison"]; //Name of the worksheet``` would need to be changed in this new method so that it reflects the desired worksheet.  