# Discovery Piscine – Module 0: Python

**42 Amman | Discovery Piscine**

## Overview

Module 0 introduces the fundamentals of using the Linux terminal and writing Python scripts. It focuses on navigating the filesystem, creating directories and files, and executing basic Python programs.

## Learning Objectives

- Understand how to use the terminal and command line.
- Navigate and manage directories using shell commands.
- Create and organize files and folders.
- Write and execute basic Python scripts.
- Understand standard output and newline characters.

## Project Structure

```text
module0/
├── ex00/
├── ex01/
│   └── 42.py
└── ex02/
    └── hello_world.py
```

## Exercises

### Exercise 00 – The Basic

Create the required directory structure using terminal commands.

Commands practiced:
- `mkdir` – Create directories.
- `cd` – Navigate between directories.

### Exercise 01 – My First Script

Create a Python script named `42.py` that displays the number `42`.

**Code:**

```python
print(42)
```

**Run:**

```bash
python3 42.py
```

**Expected output:**

```text
42
```

### Exercise 02 – Hello World

Create a Python script named `hello_world.py` that displays `Hello World`.

**Code:**

```python
print("Hello World")
```

**Run:**

```bash
python3 hello_world.py
```

**Expected output:**

```text
Hello World
```

## Testing

To verify that the output ends with a newline, use:

```bash
python3 42.py | cat -e
python3 hello_world.py | cat -e
```

Expected output:

```text
42$
Hello World$
```

## Technologies and Tools

- **Python 3**
- **Bash**
- **Linux Terminal**
- **Nano Text Editor**

## Evaluation

The exercises are evaluated through peer evaluation. Students must demonstrate that their scripts execute correctly and explain the commands and methods used to complete the exercises.

**Note:** All project files must remain locally available on the learner's machine. Git submission is not required.

---

*42 Amman – Discovery Piscine | Module 0*
