# Student record manager

A small command-line program in Python for adding, viewing, searching and deleting student records.

## Run it

You need Python 3.6 or newer. There is nothing else to install.

```
git clone https://github.com/alaminnafim/student-management-system.git
cd student-management-system
python student_manager.py
```

Choose an action from the menu:

```
1. Add students.
2. Show students.
3. Search students.
4. Delete students
```

## How it works

Each record is a dictionary with a name, age and grade, kept in a list. Each menu action has its own function, and search ignores upper and lower case.

## Limits

- It runs one action each time you start it.
- Records are kept in memory, so changes are not saved when it closes. It starts with ten sample students.

## Author

Al Amin Khan Nafim · [Portfolio](https://alaminnafim.github.io/portfolio/)
