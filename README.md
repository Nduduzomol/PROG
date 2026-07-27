# QuickChat Messaging System
**PROG5121 – Programming 1A PoE**

## Student Details

**Student Name:** _______________________

**Student Number:** _______________________

---

# Project Description

QuickChat is a Java console application developed as part of the PROG5121 Programming 1A Portfolio of Evidence (PoE).

The application allows users to:

- Register a new account
- Log into the system
- Send messages
- Store messages
- Disregard messages
- Generate Message IDs
- Generate Message Hashes
- Search messages
- Delete messages using the Message Hash
- Read stored messages from a JSON file
- Display reports using parallel arrays

The project was developed using Java and Visual Studio Code.

---

# Project Structure

```
src
│
├── MainApp.java
├── User.java
├── LoginService.java
├── ValidationUtil.java
├── Message.java
├── MessageService.java
├── JsonMessageManager.java
└── stored_messages.json
```

---

# Features Implemented

## Part 1

✔ User Registration

✔ Username Validation

✔ Password Complexity Validation

✔ South African Cell Number Validation

✔ User Login

✔ Login Status

---

## Part 2

✔ Send Messages

✔ Store Messages

✔ Disregard Messages

✔ Generate 10-digit Message ID

✔ Generate Message Hash

✔ Message Length Validation

✔ Recipient Validation

✔ Display Message Details

---

## Part 3

✔ Parallel Arrays

✔ Search by Message ID

✔ Search by Recipient

✔ Display Longest Message

✔ Delete Message using Message Hash

✔ Read Messages from JSON

✔ Display Complete Message Report

✔ Display Message IDs and Hashes

---

# Technologies Used

- Java 21
- Visual Studio Code
- JSON
- Parallel Arrays

---

# Running the Project

Open the project in Visual Studio Code.

Open the terminal inside the **src** folder.

Compile the application:

```
javac MainApp.java
```

Run the application:

```
java MainApp
```

---

# JSON Storage

Stored messages are saved in:

```
stored_messages.json
```

The file is automatically updated whenever a message is stored.

---

# Notes

- This project uses **parallel arrays** as required by the assessment.
- Message IDs are generated automatically as unique 10-digit numbers.
- Message Hashes are generated automatically for every message.
- Message deletion is performed using the Message Hash.
- The application is console-based and does not use any GUI components.

---

# Author

Student Name: _______________________

Student Number: _______________________

Module: PROG5121 Programming 1A

Year: 2026
