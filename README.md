Name : Dolly singh
Company : Codtech IT Solutions
Domain : C Programming
Internship period : 03 June 2026 - 01 July 2026
# Simple Text Editor in C

## Overview

This project is a Simple Text Editor developed in the C programming language. It demonstrates the use of file handling operations to create, write, save, and read text files through a command-line interface. The application allows users to enter text, store it in a file, and display the saved content.

The project is designed for beginners who want to learn file management and input/output operations in C.

## Features

* Create a new text file
* Write multiple lines of text
* Save text to a file
* Read and display file contents
* User-friendly command-line interface
* Error handling for file operations

## Technologies Used

* C Programming Language
* Standard Input/Output Library (`stdio.h`)
* Standard Library (`stdlib.h`)
* File Handling Functions

## Working Principle

The program first prompts the user to enter a file name. It then creates or opens the specified file in write mode and allows the user to enter text. The entered content is saved to the file using file handling functions such as `fopen()`, `fputs()`, and `fclose()`.

After saving the text, the program reopens the file in read mode and displays its contents using `fgets()`. This demonstrates both writing to and reading from files in C.

## Learning Objectives

This project helps in understanding:

* File creation and management
* Reading and writing files in C
* Use of file pointers (`FILE *`)
* Input and output operations
* Error handling in file processing
* Command-line application development

## Functions Used

* `fopen()` – Opens or creates a file
* `fclose()` – Closes a file
* `fputs()` – Writes text to a file
* `fgets()` – Reads text from a file
* `scanf()` – Accepts user input
* `printf()` – Displays output

## Future Enhancements

The following features can be added to improve the project:

* Open existing files
* Edit file content
* Search for specific words
* Replace text
* Count words, lines, and characters
* Save As functionality
* Multiple file support

## Conclusion

The Simple Text Editor is a beginner-friendly project that demonstrates the fundamentals of file handling in C. It provides practical experience with creating, saving, and reading files, making it an excellent project for learning and understanding file operations in programming.
