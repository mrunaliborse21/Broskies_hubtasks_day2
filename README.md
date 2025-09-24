# Broskies_hubtasks_day2
📌 Task Explanation: To-Do List Application (Console-based)

Objective

The goal of this task was to implement a simple To-Do List Manager in Python. A To-Do list helps users keep track of tasks they need to complete. The application should allow adding, removing, and viewing tasks, and the tasks must be persistent (saved to a file) so they are available even after closing the program.

What We Built

We created a Console-based To-Do List Application (todo.py) with the following features:

View Tasks → Displays all the current tasks with numbers.
Add Task → Allows the user to input a new task and save it.
Remove Task → Lets the user delete a task by selecting its number.
Persistent Storage → All tasks are saved in a text file (tasks.txt), so they remain available next time the program is run.
User-friendly Menu → Provides a simple menu to navigate the application.
Why We Built It

To practice Python fundamentals: lists, file handling, functions, loops, and user input.

To demonstrate how to build a real-world utility app with persistence.

To create something that is simple, practical, and extendable (later we could add deadlines, priorities, or task completion status).

This project reflects the use of software engineering basics — modular design, persistence, and user interaction.

How We Built It

We followed these steps:

Data Structure
Used a list to store tasks in memory.

Example: ["Buy groceries", "Complete homework", "Go jogging"].

Persistence with Files
Used a text file (tasks.txt) to store tasks permanently.

Functions load_tasks() and save_tasks() handle reading and writing tasks.

Used Python’s built-in open() function for file operations.

Core Functionalities
View tasks: Iterates through the list and displays tasks with numbering.

Add task: Takes input from user, appends to list, and saves to file.

Remove task: Deletes a task by index and updates the file.

Menu-driven Program
Implemented a loop with choices so users can select operations.

Keeps running until the user chooses to exit.

Sample Program Flow

==== To-Do List Menu ====

View Tasks
Add Task
Remove Task
Exit Choose an option (1-4): 2 Enter a new task: Finish Python homework Task 'Finish Python homework' added successfully.
==== To-Do List Menu ====

View Tasks
Add Task
Remove Task
Exit Choose an option (1-4): 1
Your To-Do List:

Finish Python homework
Outcome

A persistent CLI To-Do List Application.

Demonstrates Python basics (lists, functions, file handling, loops, conditionals).

Can be extended later (add priorities, deadlines, mark tasks as complete, etc.).
