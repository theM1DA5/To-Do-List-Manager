# To-Do List Manager

A simple command-line To-Do List application written in Python. It allows users to organize tasks into topics and manage them through an interactive menu.

## Features

- Display all task topics and their tasks.
- Create new topics.
- Add multiple tasks to a topic.
- Delete existing topics.
- Rename existing topics.
- Delete selected tasks by their list numbers.
- Use an interactive command-line menu.

## Technologies

- Python
- Dictionaries
- Lists
- Functions
- Loops and conditional statements
- `time` module

## Project Structure

```text
To-Do List Manager/
│
├── to-do.py
└── README.md
```

## Requirements

- Python 3.x

No external libraries are required.

## How to Run

Run the following command in your terminal:

```bash
python to-do.py
```

## Data Storage

Tasks and topics are stored in Python dictionaries and lists during program execution.

**Note:** The application does not currently save data to a file or database. All topics and tasks are lost when the program exits.

## Project Status

**Basic Implementation**

The application provides basic task and topic management functions. Input validation, data persistence, and some input-handling cases still need improvement.
