# Address Book in C

A console-based Address Book application developed using the C programming language.

This project allows users to create, search, edit, delete, display, and save contact information.

## Features

1. Create new contacts
2. Search contacts by:
  2.a. Name
  2.b. Phone number
  2.c. Email
3. Edit contact information:
  3.a. Name
  3.b. Phone number
  3.c. Email
4. Delete contacts by:
  4.a. Name
  4.b. Phone number
  4.c. Email
5. Display all saved contacts
6. Save contacts to a text file
7. Validate names, phone numbers, and email addresses
8. Prevent duplicate phone numbers and email addresses

## Contact Information

Each contact contains:

* Name
* Phone Number
* Email Address

## Technologies Used

* C Programming
* Structures
* Arrays
* Strings
* Functions and loops
* string.h
* ctype.h
* File handling

## Project Structure

address-book-c/
│
├── addressbook1.c
└── README.md

When the Save option is used, the program creates an addressbook.txt file containing the contact information.

## How to Run

1. Clone the repository

git clone https://github.com/ardrasmohan/address-book-c.git

2. Open the project directory

cd address-book-c

3. Compile the program

gcc addressbook1.c -o addressbook

4. Run the program

./addressbook


## Menu

The program provides the following options:

1. Create contact
2. Search contact
3. Edit contact
4. Delete contact
5. List all contacts
6. Save contacts
7. Exit


## Validation

The program includes validation for:

* Names containing letters and spaces
* Phone numbers containing digits
* Phone number length
* Duplicate phone numbers
* Email format
* Duplicate email addresses

## Author

Ardra S Mohan

B.Tech Student

## Project

Project 1 – Address Book
