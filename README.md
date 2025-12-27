I designed this **Student Progress Tracking System** as a Python-based utility to automate the generation of academic report cards. Instead of manually calculating averages and grades, this tool streamlines the process by accepting raw student data and instantly producing a formatted performance summary.

### **Key Features**

* **Dynamic Subject Entry:** I built the system to be flexible; rather than assuming a fixed number of classes, it asks the user exactly how many subjects they wish to enter and adjusts the input loop accordingly.
* **Smart Calculation Logic:**
* **Grading:** The system automatically calculates the total and average marks. It then assigns a letter grade (A, B, C, D) based on the average—for instance, an average above 75 earns a 'B'.
* **Strict Pass/Fail Check:** I included a validation step that checks every individual subject score. If a student scores below 35 in *any* single subject, the final result is marked as "FAIL," regardless of their overall average.


* **Interactive Menu System:** The program runs on a continuous loop. After viewing a report, the user is presented with options to view the report again, start over with a new student, or exit the application, making it easy to use for multiple entries in one sitting.

