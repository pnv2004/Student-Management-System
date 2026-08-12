# Student Management System 📚

A console-based Student Management System built with **Java**, **JDBC**, and **MySQL**. The project follows the **MVC architecture** and uses a **DAO layer** to separate application logic from database operations.

## 📌 Project Overview

The application provides a menu-driven interface for managing student and academic information. It supports operations such as adding, updating, deleting, and retrieving student records, along with management modules for courses, departments, faculties, exams, grades, programs, classes, and authorities.

The project demonstrates practical use of Java database connectivity, object-oriented design, MVC architecture, DAO pattern, prepared statements, configuration management, connection pooling, and JUnit 5 testing.

## 🛠️ Technologies Used

- **Java**
- **JDBC (Java Database Connectivity)**
- **MySQL**
- **JUnit 5**
- **MVC (Model-View-Controller)**
- **DAO (Data Access Object)**
- **PreparedStatement**

## ✨ Features

### Student Management

- Add a student
- Update student information
- Delete a student
- Retrieve a student by ID
- Retrieve all students

### Other Management Modules

The application also contains controllers, views, models, and DAO implementations for:

- Authorities
- Classes
- Courses
- Departments
- Exams
- Faculties
- Grades
- Programs
- Students

## 🏗️ Architecture

The project follows an MVC-based structure with a DAO layer for database access.

```text
User
  ↓
View
  ↓
Controller
  ↓
DAO / DAO Implementation
  ↓
JDBC
  ↓
MySQL Database
```

### Model

The `model` package contains Java classes representing application entities such as `Student`, `Course`, `Faculty`, `Department`, `Exam`, `Grade`, and `Program`.

### View

The `view` package handles command-line interaction with the user and displays menus and results.

### Controller

The `controller` package manages application flow and connects user actions from the View with the appropriate DAO operations.

### DAO

The `data` package contains DAO interfaces and implementations. These classes handle database operations using JDBC.

### Query Constants

SQL statements are maintained in dedicated classes under `data/query`, keeping database queries organized and separate from the DAO implementation logic.

## 🗄️ Database & JDBC

The project uses **MySQL** for persistent data storage and **JDBC** for communication between Java and the database.

Database operations use `PreparedStatement` to pass values to SQL queries in a structured and safer way.

The `DatabaseManager` class manages database connections through a reusable connection pool. The connection pool is initialized with a maximum size of 10 connections, and connections can be obtained and returned for reuse.

## ⚙️ Configuration

Database settings are loaded from:

```text
src/main/resources/config.properties
```

Configure the following properties for your local MySQL installation:

```properties
db.url=your_database_url
db.username=your_username
db.password=your_password
```

Do not commit real database credentials to a public repository.

The `ConfigLoader` utility loads these properties and follows the Singleton pattern so that one configuration loader instance is reused by the application.

## 🧪 Testing

The project includes **JUnit 5** tests for model classes and utility classes such as:

- `StudentTest`
- `CourseTest`
- `FacultyTest`
- `DepartmentTest`
- `ConfigLoaderTest`
- `DatabaseManagerTest`

Test resources are available under:

```text
src/test/resources/
```

## 📁 Project Structure

```text
StudentManagementSystem-main/
├── lib/
│   ├── junit-platform-console-standalone-1.10.0.jar
│   ├── mysql-connector-j-8.1.0.jar
│   └── ojdbc11.jar
│
├── src/
│   ├── main/
│   │   ├── java/com/studentmanagementsystem/
│   │   │   ├── Main.java
│   │   │   ├── controller/
│   │   │   ├── data/
│   │   │   │   └── query/
│   │   │   ├── model/
│   │   │   ├── util/
│   │   │   └── view/
│   │   └── resources/
│   │       ├── config.properties
│   │       └── images/
│   │
│   └── test/
│       ├── java/
│       └── resources/
│
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have:

- Java JDK installed
- MySQL Server installed and running
- Git installed

### 1. Clone the Repository

```bash
git clone https://github.com/pnv2004/Student-Management-System.git
cd Student-Management-System
```

### 2. Configure MySQL

Create/configure the required MySQL database and update:

```text
src/main/resources/config.properties
```

with your database URL, username, and password.

### 3. Make Sure the JDBC Driver Is Available

The project includes the MySQL JDBC driver in the `lib` directory:

```text
lib/mysql-connector-j-8.1.0.jar
```

### 4. Compile and Run

The source files use the `main.java.com.studentmanagementsystem` package structure, so compile from the project root with the appropriate classpath. On Windows, for example:

```cmd
javac -cp "lib/*" -d bin src/main/java/com/studentmanagementsystem/*.java src/main/java/com/studentmanagementsystem/controller/*.java src/main/java/com/studentmanagementsystem/data/*.java src/main/java/com/studentmanagementsystem/data/query/*.java src/main/java/com/studentmanagementsystem/model/*.java src/main/java/com/studentmanagementsystem/util/*.java src/main/java/com/studentmanagementsystem/view/*.java
```

Then run:

```cmd
java -cp "lib/*;bin" main.java.com.studentmanagementsystem.Main
```

> **Note:** The exact database schema and credentials depend on your local MySQL setup.

## 🔄 Application Flow

A typical student operation follows this flow:

```text
User
 ↓
StudentView
 ↓
StudentController
 ↓
StudentDAO
 ↓
StudentDAOImpl
 ↓
DatabaseManager
 ↓
JDBC / PreparedStatement
 ↓
MySQL
```

For example, when adding a student, the View collects the student's details, the Controller passes the data to the DAO, and the DAO performs the database operation through JDBC.

## 👨‍💻 My Contribution

My main contribution to this project was working on the **CRUD operations for student data using JDBC and MySQL**.

I worked with:

- Creating student records
- Reading student records
- Updating student information
- Deleting student records
- Connecting Java application code with the MySQL database using JDBC
- Writing and working with SQL queries through the DAO layer

## 🔮 Future Improvements

Possible improvements include:

- Adding a graphical or web-based user interface
- Adding stronger input validation and user-friendly error messages
- Adding authentication and role-based access control
- Adding more automated integration tests for database operations

## 📄 License

This project is available under the license included in the repository.
