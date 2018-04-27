# Required Code Change
There is a line at the top of the calc.aspx.cs file.
```static string path = "Put path to local Excel file here"; //Path to the excel file for calculations (THIS MUST BE EXACT).```
This string needs to contain the path to the excel file on whatever system is hosting the site.  For example, if the site is being hosted on the C drive and the CNC.xlsm file is in a folder called CNC, the path would look like ```"C:\\CNC\CNC.xlsm"```
This is the only code that needs changed in order for the Excel connection to function.