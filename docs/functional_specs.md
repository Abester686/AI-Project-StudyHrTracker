# Functional Specifications
**Project: Study Hours Tracker**

### 1. Project Goals
The goal of this project is to create a C++ application that helps students and organizations track weekly study hours. Users can manage study records, calculate missing hours and fines, and compare student performance through a leaderboard.

### 2. Learning Objective
Learn how to use C++ vectors and structs to organize data, implement searching and updating operations, and use AI and Google Tests to develop and verify working code.

### 3. Program Features

**Display Study Records**
- Load student records from a CSV file.
- Display student names, weeks, and completed hours.

**Search for Students**
- Search for a record using a student's name and week.
- Display the matching record or a message if it doesn't exist.

**Add and Update Records**
- Add new student study records.
- Update the hours of existing records.
- Prevent duplicate student-week records.

**Calculate Missing Hours and Fines**
- Require 10 study hours per week.
- Calculate missing hours and charge $2.50 per missing hour.

**Student Leaderboard**
- Calculate each student's total completed hours.
- Rank students from highest to lowest.

### 4. User Interaction and Boundary Conditions
Users interact with the program through a numbered terminal menu. The application reads 30 records from a CSV file, and changes remain in memory rather than being saved to the file.

The program rejects negative hours when adding or updating records, prevents duplicate entries, and handles nonexistent records. Invalid menu choices display an error message.