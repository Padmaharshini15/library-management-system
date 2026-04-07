# Library Management System

## Overview
A console-based Library Management System developed using Core Java and Maven.  
The application allows users to manage books efficiently through a menu-driven interface.

## Features
- Add Book
- View All Books
- Issue Book
- Return Book
- Search Book by ID
- Input validation and status tracking

## Technologies Used
- Java
- Maven
- OOP (Object-Oriented Programming)
- Java Collections Framework (ArrayList)

## 🏗 Project Structure

library-management-system  
│  
├── pom.xml  
└── src  
&nbsp;&nbsp;&nbsp;&nbsp;├── main  
&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;└── java  
&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── com.lms  
&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── model (Book.java)  
&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── service (LibraryService.java)  
&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── main (Main.java)  
&nbsp;&nbsp;&nbsp;&nbsp;└── test

## How to Run
1. Clone the repository
2. Open the project in IntelliJ IDEA
3. Ensure JDK is configured
4. Run `Main.java`

## Concepts Applied
- Separation of Concerns (Model-Service-Main)
- Encapsulation
- Boolean state management
- Linear search (O(n))
- Basic console-based UI handling

