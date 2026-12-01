# Student Grading System

## Assigned Category
Education

## Project Description
The Student Grading System is a console-based C++ application that records a student's basic information and weighted course assessments, computes a weighted final average, assigns a letter grade and pass/fail status, and displays a formatted official grade report. It solves the problem of manually calculating weighted scores and grading remarks in a repeatable, menu-driven workflow.

## Features
- Collects and stores student details (name and student ID).
- Provides an interactive menu loop to enter or update grades, view the grade report, or exit.
- Computes a weighted average using fixed assessment weights: Quiz (20%), Assignment (20%), Midterm (30%), and Final Exam (30%).
- Converts the weighted average into a letter grade (`A`, `B`, `C`, `D`, or `F`) and determines `PASSED` or `FAILED` status (passing threshold: 75).
- Displays a structured grade report with tailored remarks based on the letter grade.
- Prevents viewing a grade report before grades have been entered.

## How to Run the Program
1. Open a terminal or command prompt in the directory containing `main.cpp`.
2. Compile the program using a C++ compiler (such as `g++`):
   ```bash
   g++ -std=c++17 main.cpp -o grading_system

## Functions Used

- `void displayMenu()`
Displays the interactive menu options (1. Enter / Update Grades, 2. View Official Grade Report, 3. Exit) and prompts the user for a menu choice.

- `float computeAverage(float quiz, float assignment, float midterm, float finals)`
Calculates and returns the weighted final average based on the formula: (quiz * 0.20) + (assignment * 0.20) + (midterm * 0.30) + (finals * 0.30).

- `char getLetterGrade(float average)`
Evaluates the computed weighted average and returns the corresponding letter grade ('A' for 90+, 'B' for 85–89, 'C' for 80–84, 'D' for 75–79, and 'F' for below 75).

- `void displayReport(string name, int studentID, float quiz, float assignment, float midterm, float finals, float average, char LetterGrade)`
Formats and prints the official grade report, including student details, individual assessment scores, weighted average, letter grade, pass/fail status, and remarks.

## Sample Input and Output

```
Enter Student Name: Juan Dela Cruz
Enter Student ID: 20261234

====================================
        GRADING SYSTEM MENU         
====================================
1. Enter / Update Grades
2. View Official Grade Report
3. Exit
Choose an option (1-3): 1

--- Enter Grades (0 - 100) ---
Quiz Grade (20%): 90
Assignment Grade (20%): 88
Midterm Grade (30%): 94
Final Exam Grade (30%): 92

Grades saved and calculated! Select option 2 to view the report.

====================================
        GRADING SYSTEM MENU         
====================================
1. Enter / Update Grades
2. View Official Grade Report
3. Exit
Choose an option (1-3): 2

====================================
          OFFICIAL REPORT           
====================================
Student Name : Juan Dela Cruz
Student ID   : 20261234
------------------------------------
Quiz (20%)   : 90
Assign (20%) : 88
Midterm (30%): 94
Finals (30%) : 92
------------------------------------
Weighted Avg : 91.4%
Letter Grade : A
Status       : PASSED
Remarks      : EXCELLENT! Dean's Lister material
====================================

====================================
        GRADING SYSTEM MENU         
====================================
1. Enter / Update Grades
2. View Official Grade Report
3. Exit
Choose an option (1-3): 3

Exiting grading system. Goodbye!
```

## Developer Information
- Full Name: Floresca, Lana Leyn R.
- Section: TN191
- Assigned Category: Education
