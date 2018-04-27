# Tables
## UserAccount
Stores information about the user.
- UserID (Primary Key) Incremental Integer
- Email 
- Password
## UserHistory
Stores information regarding each time a user has used the tool.
- HistID (Primary Key) Incremental Integer
- UserID (Foreign Key) Integer
- CollegeCareer (Holds the name of the career chosen after college)
- HSJob (Holds the name of the career chosen after high school)
- College (Holds the name of the chosen college)
- CollegePay (Holds the salary for the college career) Integer
- HSPay (Holds the salary for the high school career) Integer
- PartTimeWork (Holds the value of the part time work field) Integer
- Gifts (Holds the value of the gifts field) Integer
- Scholarships (Holds the value of the scholarships field) Integer
- Tuition (Holds the value of the tuition for the chosen career) Integer
- StudentLoan (Holds the output value of the student loan field) Integer
- Savings (Holds the output value of the savings field) Integer
- MonthlyPayment (Holds the value of the monthly payment field) Integer
- CollegeMonthlyRaw (Holds the value of the college initial monthly raw dollar value) Integer
- CollegeInitialMonthlyRaw (Holds the value of the college initial monthly discretionary) Integer
- CollegeLifetimeDiscretionary (Holds the value of the college lifetime discretionary) Integer
- CollegeNPV (Holds the value of the college net present value) Integer
- HSMonthlyRaw (Holds the value of the high school initial monthly raw dollar value) Integer
- HSInitialMonthlyRaw (Holds the value of the high school initial monthly discretionary) Integer
- HSLifetimeDiscretionary (Holds the value of the college lifetime discretionary) Integer
- HSNPV (Holds the value of the high school net present value) Integer
- DifferenceMonthly (holds the value of the difference monthly raw dollar value) Integer
- DifferenceInitialMonthly (holds the value of the difference initial monthly discretionary) Integer
- DifferenceLifetimeDiscretionary (holds the value of the difference lifetime discretionary) Integer
- DifferenceNPV (holds the difference net present value) Integer
## Schools
Holds the information on Michigan colleges
- Name (Holds the name of the college)
- Tuition Integer
## Jobs
Holds the information on Careers from the Bureau of Labor Statistics
- Title (Holds the name of the career)
- Level (Holds the required education level)
- Pay Integer

# Future Functionality
