# My-first-project
Log in
Sign up for free
generate a code in python for a simple app

Here’s a simple Python app: a To-Do List App where you can add tasks, view them, and delete completed tasks.

Python code

python

import tkinter as tk
from tkinter import messagebox

# Create main window
app = tk.Tk()
app.title("My To-Do App")
app.geometry("400x500")
app.config(bg="#f0f4f8")

tasks = []

# Add task function
def add_task():
    task = task_entry.get()

    if task.strip():
        tasks.append(task)
        task_list.insert(tk.END, task)
        task_entry.delete(0, tk.END)
    else:
        messagebox.showwarning("Warning", "Enter a task first!")

# Delete task function
def delete_task():
    try:
        selected = task_list.curselection()[0]
        task_list.delete(selected)
        tasks.pop(selected)
    except IndexError:
        messagebox.showwarning("Warning", "Select a task to delete!")

# App heading
title = tk.Label(
    app,
    text="MY TO-DO LIST",
    font=("Arial", 22, "bold"),
    bg="#f0f4f8",
    fg="#2563eb"
)
title.pack(pady=20)

# Task input
task_entry = tk.Entry(app, font=("Arial", 14), width=25)
task_entry.pack(pady=10)

# Add button
add_button = tk.Button(
    app,
    text="Add Task",
    command=add_task,
    bg="#2563eb",
    fg="white",
    font=("Arial", 12),
    width=15
)
add_button.pack(pady=5)

# Task list
task_list = tk.Listbox(
    app,
    font=("Arial", 12),
    width=35,
    height=12
)
task_list.pack(pady=15)

# Delete button
delete_button = tk.Button(
    app,
    text="Delete Selected Task",
    command=delete_task,
    bg="#dc2626",
    fg="white",
    font=("Arial", 12)
)
delete_button.pack(pady=10)

# Run app
app.mainloop()
How to run it
Install Python on your computer.

Open VS Code, PyCharm, or IDLE.

Create a file called todo_app.py.

Paste the code into the file.

Run:


bash
python todo_app.py
What the app can do
Add new tasks.

Display tasks in a list.

Delete selected tasks.

Show warnings when input is missing.

Ask ChatGPT

