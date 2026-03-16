#  Library Management System – SQL Project

##  Project Overview

This project demonstrates the design and implementation of a Library Management System database using SQL and MySQL Workbench. The system manages information related to branches, employees, books, customers, book issues, and book returns.

The project focuses on database design, table relationships, and SQL queries to retrieve meaningful information from the database.

---

##  Database Tables

The database contains the following tables:

### 1. Branch

* Branch_no (Primary Key)
* Manager_Id
* Branch_address
* Contact_no

### 2. Employee

* Emp_Id (Primary Key)
* Emp_name
* Position
* Salary
* Branch_no (Foreign Key → Branch table)

### 3. Books

* ISBN (Primary Key)
* Book_title
* Category
* Rental_Price
* Status
* Author
* Publisher

### 4. Customer

* Customer_Id (Primary Key)
* Customer_name
* Customer_address
* Reg_date

### 5. IssueStatus

* Issue_Id (Primary Key)
* Issued_cust (Foreign Key → Customer table)
* Issued_book_name
* Issue_date
* Isbn_book (Foreign Key → Books table)

### 6. ReturnStatus

* Return_Id (Primary Key)
* Return_cust
* Return_book_name
* Return_date
* Isbn_book2 (Foreign Key → Books table)

---

##  Features Implemented

* Database creation using SQL
* Table creation with Primary Keys
* Foreign Key relationships between tables
* Data insertion into all tables
* SQL queries for retrieving and analyzing data

---

##  SQL Queries Implemented

1. Retrieve the book title, category, and rental price of all available books.
2. List employee names and their respective salaries in descending order.
3. Retrieve the book titles and the corresponding customers who have issued those books.
4. Display the total count of books in each category.
5. Retrieve employee names and their positions for employees with salary above ₹50,000.
6. List customers who registered before 2022-01-01 and have not issued any books.
7. Display the branch numbers and the total count of employees in each branch.
8. Display the names of customers who issued books in June 2023.
9. Retrieve book titles from the book table containing History category.
10. Retrieve branch numbers along with the count of employees for branches having more than 5 employees.
11. Retrieve the names of employees who manage branches and their respective branch addresses.
12. Display the names of customers who issued books with a rental price higher than ₹25.

---

##  Technologies Used

* SQL
* MySQL Workbench
* Relational Database Design

---

##  Learning Outcomes

Through this project I learned:

* Relational database design
* Primary Key and Foreign Key relationships
* SQL data manipulation (INSERT, SELECT)
* JOIN operations
* Filtering and aggregation queries

---

##  Conclusion

This project demonstrates how a relational database system can be used to manage library operations efficiently. It highlights the use of SQL queries and table relationships to store and retrieve structured data.

---

##  Author

Shamsiya KP

