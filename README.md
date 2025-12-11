Here is your improved **README.md** with **bold headings**, matching the exact style of the Smart TV README you shared:

---

# **📚 University Research & Course Management System (URCMS)**

A complete **Oracle SQL–based database project** that manages university departments, courses, faculty, students, enrollments, research projects, project members, and publications.
This project demonstrates strong concepts of **database design**, **constraints**, **relationships**, **joins**, **views**, **triggers**, and **PL/SQL programming**.

---

## **Features**

* Complete relational database schema with **DDL (CREATE TABLE, constraints, indexes)**
* Fully populated **sample data** for testing and demonstrations
* **Trigger** to prevent exceeding section capacity during enrollment
* **Stored Procedure** for inserting new publication records
* **View** that merges faculty and student project members
* Includes **joins**, **subqueries**, **grouping**, and advanced SQL operations
* A real-world simulation of a university's academic and research workflow

---

## **Modules Included**

### **1. Department Management**

Stores academic departments with unique names and locations.

### **2. Faculty Management**

Handles faculty personal info, roles, and department assignments.

### **3. Student Management**

Manages student details, enrollment year, and academic department.

### **4. Course & Section Management**

Organizes courses, credit hours, sectioning, and faculty assignment.

### **5. Enrollment System**

Registers students into sections with grade records and capacity validation.

### **6. Research Project Tracking**

Tracks projects, PIs (Principal Investigators), member roles, and durations.

### **7. Publications**

Stores journal articles, conference papers, research reports, and DOIs.

---

## **How It Works**

1. Run the **DDL scripts** to create all tables and enforce constraints.
2. Insert **sample data** to populate the database.
3. Use the **trigger** to validate section capacity on enrollment.
4. Use the **Add_Publication** procedure to insert publication records.
5. Query the **vw_project_members** view to see consolidated project members.
6. Execute the **required SQL queries** to test and validate the system.

---

## **Example Queries**

### **List Students with Department**

```sql
SELECT s.FirstName, s.LastName, d.DeptName
FROM Student s
JOIN Department d ON s.DeptID = d.DepartmentID;
```

### **Publications per Project**

```sql
SELECT ProjectID, COUNT(*)
FROM Publication
GROUP BY ProjectID;
```

### **View of Project Members**

```sql
SELECT * FROM vw_project_members;
```

---

## **Technologies Used**

* **Database:** Oracle SQL & PL/SQL
* **Tools:** Oracle SQL Developer / Oracle Live SQL
* **Concepts:**

  * Database Design
  * Keys & Constraints
  * Cascading Deletes
  * Triggers
  * Stored Procedures
  * Views
  * Joins, Subqueries, Group By


---

## **Author**

**Rasool Bux**

A dedicated software engineering student with strong interest in database systems, problem-solving, and building real-world academic applications.


 
