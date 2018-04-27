# Overview of Connection Strings

Connection strings are used to connect to a database server.  In order to maintain security, I have removed the connection string from this version of the code.  Information on them can be found here: https://www.connectionstrings.com/

# Example Connection String

For this project, the following connection string was used:
```
"Data Source=IP ADDRESS,PORT;Network=DBMSSOCN;Initial Catalog=DATABASE NAME;User ID=USERNAME;Password=PASSWORD"
```

All of the sensitive data has been removed, but the format is correct and will work for connecting to a Microsoft SQL server.  This connection string needs to be placed in each of the .aspx.cs files in order to connect to the database.  There are sections of code near the top of the C# where the connection string variable are defined.
```static string connectionString = "";```

