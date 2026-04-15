## Quiz Game (OOP Version) 🧠📊

This project is a terminal-based quiz game built using Object-Oriented Programming in Python.
It demonstrates how multiple classes work together to create a structured and scalable quiz system.

The program loads question data, converts it into objects, and runs an interactive quiz while tracking the user's score.

---

## Features
1. Uses OOP architecture
2. Converts raw question data into objects
3. Runs quiz interactively in terminal
4. Tracks score dynamically
5. Displays final results after completion
6. Clean modular file structure

---

## Project Structure

A. main.py

Controls program execution:

- builds question objects

- creates question bank

- initializes quiz engine

- runs quiz loop

B. question_model.py

Defines the Question class:

Stores:

- question text

- correct answer

C. quiz_brain.py

Handles quiz logic:

- tracks question number

- checks answers

- updates score

- controls quiz progression

D. data.py

Contains quiz questions stored as dictionaries.

## How It Works

Program flow:

Load question data
        ↓
Convert into Question objects
        ↓
Store inside question_bank
        ↓
Pass to QuizBrain class
        ↓
Run quiz loop
        ↓
Display final score

---

## Concepts Practiced

This project demonstrates:

-Object-Oriented Programming
-Class interaction
-Data abstraction
-Modular code structure
-Loops with condition-based execution
-Score tracking systems

---

## Tech Stack
Python (Intermediate Level)
