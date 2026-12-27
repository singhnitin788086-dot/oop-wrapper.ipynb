# oop-wrapper.ipynb

Employee Management System Using Python OOP
A menu-driven Employee Management System developed in Python to demonstrate Object-Oriented Programming (OOP) concepts, including classes, objects, inheritance, constructors, method overriding, and the use of super().
Project Overview
This project models three types of records: Person, Employee, and Manager. It uses an inheritance hierarchy so that employee-related classes can reuse the common attributes and methods defined in their parent classes.

Users interact with the program through a console menu. They can create person, employee, and manager records, display the stored details, and exit the application.
Objectives
- Understand how to define and use Python classes and objects.
- Apply single and multilevel inheritance.
- Reuse parent-class constructors and methods with super().
- Override methods in child classes.
- Store multiple objects in Python lists.
- Build a simple interactive, menu-driven program.
OOP Concepts Demonstrated
Concept	How it is used
Class and Object	Person, Employee, and Manager classes create individual records.
Constructor (__init__)	Initializes the attributes of each object.
Inheritance	Employee inherits from Person; Manager inherits from Employee.
super()	Calls parent-class constructors and show_details() methods.
Method Overriding	Each child class extends the show_details() method.
Object Storage	Lists store multiple Person, Employee, and Manager objects.
Class Structure
Person
  |
  v
Employee
  |
  v
Manager
Class Attributes
- Person: name, age
- Employee: inherits name, age; adds emp_id, salary
- Manager: inherits employee details; adds department
Each class provides a show_details() method. Child classes call the parent implementation and then display their additional information.
Application Features
1. Create a Person – stores a person's name and age.
2. Create an Employee – stores name, age, employee ID, and salary.
3. Create a Manager – stores employee details and department.
4. Show Details – displays all records currently stored during the program session.
5. Exit – ends the menu loop.
The program also uses issubclass() to demonstrate the inheritance relationships between the classes.
Technologies Used
- Python 3
- Object-Oriented Programming
- Python lists
- Conditional statements and loops
- Console input/output
How to Run
1. Install Python 3.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run the Python file:
python employee_management_system.py
If you are using Jupyter Notebook, open the notebook and run the code cell.
Example Menu
Python OOP Project - Employee Management System
1. Create a person
2. Create an employee
3. Create a manager
4. Show details
5. Exit
Choose an option and enter the requested information. Select Show details to view the records created in the current run.
Project Structure
Employee-Management-System-OOP/
│
├── employee_management_system.py
├── oop_employee_management.ipynb
└── README.md
Use the filenames that match the files you upload to your repository.
Current Scope and Limitations
- Records are stored in lists in memory and are available only while the program is running.
- The current version does not save records to a database or file.
- Input validation and exception handling for invalid data entry are not implemented.
- The application is a console-based learning project, not a production HR system.
Learning Outcome
This project provides practical experience in organizing code with classes, reusing functionality through inheritance, extending parent behavior through method overriding, and managing multiple objects in an interactive Python application.
Project: Employee Management System Using Python OOP
Language: Python
