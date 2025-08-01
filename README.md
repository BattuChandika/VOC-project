# 📝 Personal To-Do List Application

## 📌 Objective

Build a simple Python-based Personal To-Do List Application that allows users to:
- Add, view, edit, and delete tasks
- Mark tasks as completed
- Categorize tasks (e.g., Work, Personal, Urgent)
- Persist data using a local file (JSON)
- Interact via a user-friendly command-line interface

---

## 📁 Project Structure


---

## ⚙️ Setup Instructions

### ✅ Prerequisites
- Python 3.x installed on your machine

### ▶️ Running the App

1. Open a terminal in the project folder
2. Run the script:
```bash
python todo.py
Task Management
Add new tasks with a title, description, and category

View the list of tasks

Mark tasks as completed

Delete tasks
Categorization
Users can categorize tasks into:

Work

Personal

Urgent

Or any custom category
Data Persistence
All tasks are stored in a local tasks.json file
User Interface
CLI Menu Options:
Automatically loaded and saved across sessions
1. Add Task
2. View Tasks
3. Mark Task Completed
4. Delete Task
5. Exit
User Interaction:
Users are prompted step-by-step

Application provides feedback after each action
 Code Overview
Task Class
class Task:
    def __init__(self, title, description, category):
        self.title = title
        self.description = description
        self.category = category
        self.completed = False

    def mark_completed(self):
        self.completed = True
File Handling:
import json

def save_tasks(tasks):
    with open('tasks.json', 'w') as f:
        json.dump([task.__dict__ for task in tasks], f)

def load_tasks():
    try:
        with open('tasks.json', 'r') as f:
            return [Task(**data) for data in json.load(f)]
    except FileNotFoundError:
        return []
User Menu
def main():
    tasks = load_tasks()
    while True:
        print("1. Add Task")
        print("2. View Tasks")
        print("3. Mark Task Completed")
        print("4. Delete Task")
        print("5. Exit")
        
        choice = input("Choose an option: ")

        if choice == '1':
            # Add Task Code
        elif choice == '2':
            # View Tasks Code
        elif choice == '3':
            # Mark Completed Code
        elif choice == '4':
            # Delete Task Code
        elif choice == '5':
            save_tasks(tasks)
            break
Testing
Verify that:

Tasks are added, displayed, marked, and deleted properly

Data is saved in tasks.json

App behaves correctly when no file is present

Try all menu options to confirm functionality

Future Enhancements
Add task due dates and reminders

Implement task prioritization

Build a graphical interface (Tkinter)

Add filtering and search capabilities


