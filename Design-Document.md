## Purpose
The purpose of this document is to outline the design the modules of the Ocaml Todo List project. Each module will have its own page of documentation (and corresponding .mli file). 

# Entry Point
The entry point to our application will be a REPL that continuously gets user input, updates internal state (and persistence objects), and prints to the screen. This REPL will rely on a number of modules, detailed below.

# User Input Module
The Input module's purpose is to take the input from the user, and transform it into a form that can easily interact with the API for the todo-list itself. There will be a variety of commands available such as: 
* Adding items
* Editing items
* Deleting items
* Quitting
* Changing the view (based on time: month, day, etc.)
* A help command 

## NLP
The NLP module will be used by the Input module. This module does a very simplified version of NLP that can parse commands from structured text. For example, instead of following a series of steps to add a new item, it could be added with one command: "add: Finish Homework by 11:00am Saturday", using certain pre-defined delimiters to parse the command. 

# Todo List Module
This module is responsible for actually holding the internal representation of the todo list. The todo-list type is outlined more in the TodoList Module Documentation page. This module will contain functions for updating the internal state of the list, and for persistence. Internally, todos will be sorted by due-date. In order to be able to manipulate the tasks with edits, crossing them out, etc. each should have some sort of unique identifier. This could simply be a number that increases. When we display the items, the user should have some way of referring to each item. 

## Persistence module 
The Persistence module will be used by the todo-list module to keep todo-list items persistent throughout sessions. It will use the JSON format. It will periodically (after every command) write the todo-list object to a file. When the application starts up, it will first check if a todo-list exists, and load that into memory. 

# Display Module
This module is responsible for displaying the todo-list (or calendar) to the user. There are simple ways to do this, however pretty printing is preferred. This is not an easy challenge. Dynamic ascii art (with changing size fields) is a difficult task. The best approach might be to use a combination of static ascii art, and simpler displays. There will be different possible views. A simple way to view all todo-list items, a week view (maybe something simple that shows how many tasks per day and then you can select a day to view all of the tasks in a list), and a month view. Additionally, the display module might have to work with the Input module, as different views could have different commands for the user (this could get tricky and is an optional feature).
