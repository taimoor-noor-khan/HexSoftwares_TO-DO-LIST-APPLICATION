# HexSoftwares_TO-DO-LIST-APPLICATION

📄 Code Overview

This program is a console-based Task Manager in C++ that allows users to:

➕ Add new tasks

✅ Mark existing tasks as completed

📋 View all pending (incomplete) tasks

📂 View all tasks (with status)

💾 Save and load tasks using a file (tasks.txt)



---

🔷 Class: Task

Represents a single task.

Data Members:

string description → Task detail

bool completed → Task status (true = completed, false = pending)


Constructor:

Initializes description

Sets completed (default = false)




---

🔷 Class: TaskManager

Handles all operations related to tasks.
Uses vector<Task> to store the list of tasks.

📁 loadTasks()

Reads tasks from tasks.txt

Each task has 2 lines:

1. Description (string)


2. Status (0/1 → pending/completed)



Stores them in the tasks vector.



---

💾 saveTasks()

Saves all current tasks back into tasks.txt.

Each task is written as:

1. Description


2. Completed status (0/1)





---

➕ addTask()

Takes task description from user.

Adds it to tasks list with completed = false.

Saves updated list to file.



---

✅ markCompleted()

Takes task index from user.

If valid, marks that task as completed.

Saves updated list back to file.

If invalid index → shows "Invalid index".



---

📋 showPending()

Displays only tasks that are not completed.

If none found → "No pending task."









---

📋 showAllTasks()

Displays all tasks with their status:

[Completed]

[Pending]


If list is empty → "No tasks available."



---

🖥 main() Function

Creates a TaskManager object.

Loads existing tasks from file.

Shows a menu repeatedly:


1. Add Task
2. Mark Task as Completed
3. View Pending Tasks
4. View All Tasks
5. Exit

Executes the selected option until user chooses Exit.




📁 File Format: tasks.txt

Each task uses 2 lines:

1. Task description


2. Task status (0 → pending, 1 → completed)



⚠ Limitations

Tasks are indexed starting from 0 (could confuse users).

If tasks.txt is missing, program may face errors.

Input validation is weak (non-integer input can crash menu).
