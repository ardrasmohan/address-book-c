# Address Book in C

A console-based Address Book application developed using the C programming language.

This project allows users to create, search, edit, delete, display, and save contact information.

## Features

* Create new contacts
* Search contacts by:

  * Name
  * Phone number
  * Email
* Edit contact information:

  * Name
  * Phone number
  * Email
* Delete contacts by:

  * Name
  * Phone number
  * Email
* Display all saved contacts
* Save contacts to a text file
* Validate names, phone numbers, and email addresses
* Prevent duplicate phone numbers and email addresses

## Contact Information

Each contact contains:

* **Name**
* **Phone Number**
* **Email Address**

## Technologies Used

* C Programming
* Structures
* Arrays
* Strings
* Functions and loops
* `string.h`
* `ctype.h`
* File handling

## Project Structure

```text
address-book-c/
│
├── addressbook1.c
└── README.md
```

When the Save option is used, the program creates an `addressbook.txt` file containing the contact information.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/ardrasmohan/address-book-c.git
```

### 2. Open the project directory

```bash
cd address-book-c
```

### 3. Compile the program

```bash
gcc addressbook1.c -o addressbook
```

### 4. Run the program

```bash
./addressbook
```

## Menu

The program provides the following options:

```text
1. Create contact
2. Search contact
3. Edit contact
4. Delete contact
5. List all contacts
6. Save contacts
7. Exit
```

## Validation

The program includes validation for:

* Names containing letters and spaces
* Phone numbers containing digits
* Phone number length
* Duplicate phone numbers
* Email format
* Duplicate email addresses

## Author

**Ardra S Mohan**

B.Tech Student

## Project

**Project 1 – Address Book**
