 Student Management System – Java Swing + UCanAccess

A desktop application built using Java Swing that allows users to manage student records stored in an Excel file via the UCanAccess JDBC driver.
The system supports importing, exporting, adding, deleting, searching, and modifying students and their grades.

⸻

 Features

✔ File Menu
	•	Import students from a CSV/text file
	•	Export all students to a text file
	•	Exit the application

✔ Operations Menu
	•	Add a student (first name, last name, ID, sex, 10 grades — Auto average)
	•	Delete a student by ID
	•	Search for a student by ID
	•	Change a single grade
	•	Modify all grades (with optional skipping of unchanged grades)

⸻

 Database

The app connects to an Excel file located on your machine through:

jdbc:ucanaccess://Users/alihayek/Desktop/emp.xlsx

The required driver:

net.ucanaccess.jdbc.UcanaccessDriver



📑 Student Table Structure


Type         Column
-----------------------
Text         firstName
Text         lastName
Text         id
Text         sex
Number       g1–g10
Number       average




 How It Works

 * Database Connection

The app automatically loads the UCanAccess driver and opens the Excel file as a database.

 * Add Student

Prompts the user for all fields → calculates average → inserts into table.

* Delete Student

Deletes the record where id = ?.

* Search Student

Retrieves full student details including all 10 grades and the average.

* Modify Grades

User can:
	•	Change one grade
	•	OR modify all grades at once

Average is recalculated automatically.

* Import

Reads students from a comma-separated file and inserts them into the database.

* Export

Writes all students to a file using comma-separated format.

⸻

  Running the Application
	1.	Install UCanAccess
	2.	Add the required JARs to your NetBeans/Java project
	3.	Ensure the Excel database exists at:

  /Users/alihayek/Desktop/emp.xlsx

  4.	Run the program:
	
   java Main


*    Dependencies
	•	Java Swing (GUI)
	•	UCanAccess JDBC driver
	•	net.ucanaccess.jdbc.UcanaccessDriver

⸻

  GUI Overview
	•	Menus: File & Operations
	•	Dialog-based inputs via JOptionPane
	•	Fully interactive student management interface

⸻

 License

This project is for educational use.
  

