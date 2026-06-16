# Student Management System

## 📌 Project Description

The Student Management System is a Python-based console application developed using Object-Oriented Programming (OOP) concepts.

This system allows users to manage student records efficiently. Users can add new students, view student details, search students, update marks, delete records, and find the topper among all students.

---

## 🚀 Features

### 1. Add Student
- Add a new student's details:
  - Student ID
  - Name
  - Age
  - Marks

### 2. View All Students
- Displays the details of all registered students.

### 3. Search Student
- Search for a student using Student ID.
- Displays complete student information if found.

### 4. Update Marks
- Update marks of an existing student using Student ID.

### 5. Delete Student
- Remove a student record from the system using Student ID.

### 6. Display Topper
- Finds and displays the student with the highest marks.

### 7. Exit
- Safely exits the application.

---

## 🛠️ Technologies Used

- Python 3
- Object-Oriented Programming (OOP)

---

## 📂 Project Structure

---

## 🧠 OOP Concepts Used

### Class
Two classes are created:

1. `Student`
   - Stores student information.
   - Contains methods to display student details.

2. `StudentManagementSystem`
   - Handles all student operations.

---

### Object
Student objects are created using the Student class.

Example:

```python
student = Student(student_id, name, age, marks)
