# Campus Course Registration Management (CCRM) System

## Project Overview

The Campus Course Registration Management (CCRM) System is a comprehensive Java application designed to manage student registrations, course offerings, enrollments, and academic records in a university environment. This project demonstrates object-oriented programming principles, design patterns, file I/O operations, and modern Java features.

The system provides a command-line interface for managing students, courses, enrollments, and generating transcripts. It includes features for data import/export, backup operations, and comprehensive error handling.

## How to Run

### Prerequisites
- Java Development Kit (JDK) 11 or higher
- A terminal or command prompt

### Compilation and Execution

1. **Set the JDK version** (if multiple versions are installed):
   ```bash
   # Windows
   set JAVA_HOME=C:\Program Files\Java\jdk-11.0.x
   
   # Linux/Mac
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
   ```

2. **Navigate to the project directory**:
   ```bash
   cd "C:\Users\ASUS\OneDrive\Desktop\New folder"
   ```

3. **Compile the Java files**:
   ```bash
   # Compile all Java files
   javac -d . src/main/java/edu/ccrm/*/*.java
   
   # Or compile recursively
   find src/main/java -name "*.java" | xargs javac -d .
   ```

4. **Run the main application**:
   ```bash
   java edu.ccrm.cli.CCRMApp
   ```

5. **Enable assertions** (optional):
   ```bash
   java -ea edu.ccrm.cli.CCRMApp
   ```

## Evolution of Java

Java has evolved significantly since its inception in 1995. Here's a brief timeline of major milestones:

• **1995**: Java 1.0 - Initial release by Sun Microsystems
• **1997**: Java 1.1 - Inner classes, JavaBeans, JDBC, RMI
• **1998**: Java 1.2 (J2SE) - Collections Framework, Swing GUI
• **2000**: Java 1.3 - HotSpot JVM, Java Sound API
• **2002**: Java 1.4 - Assertions, Regular expressions, NIO
• **2004**: Java 5.0 - Generics, Enums, Annotations, Autoboxing
• **2006**: Java 6 - Scripting support, Compiler API
• **2011**: Java 7 - Try-with-resources, Diamond operator, NIO.2
• **2014**: Java 8 - Lambda expressions, Stream API, Date/Time API
• **2017**: Java 9 - Module system, JShell
• **2018**: Java 11 - LTS release, HTTP Client API
• **2021**: Java 17 - LTS release, Sealed classes, Records
• **2023**: Java 21 - LTS release, Virtual threads, Pattern matching

## Java Platforms

| Platform | Full Name | Target Environment | Key Features |
|----------|-----------|-------------------|--------------|
| **Java ME** | Java Micro Edition | Mobile devices, embedded systems | Lightweight runtime, limited API, optimized for resource-constrained devices |
| **Java SE** | Java Standard Edition | Desktop applications, standalone programs | Core Java APIs, JVM, development tools, rich standard library |
| **Java EE** | Java Enterprise Edition | Enterprise applications, web services | Web technologies, enterprise APIs, application servers, scalability features |

## Java Architecture

The Java architecture consists of three main components that work together to provide platform independence:

### JDK (Java Development Kit)
- **Purpose**: Complete development environment for Java applications
- **Components**: Compiler (javac), debugger, documentation generator (javadoc), archiver (jar)
- **Target Users**: Java developers and programmers
- **Includes**: JRE + development tools

### JRE (Java Runtime Environment)
- **Purpose**: Runtime environment for executing Java applications
- **Components**: JVM + Java standard libraries + supporting files
- **Target Users**: End users who need to run Java applications
- **Includes**: JVM + core libraries (but no development tools)

### JVM (Java Virtual Machine)
- **Purpose**: Executes Java bytecode and provides platform abstraction
- **Key Features**: 
  - Converts bytecode to native machine code
  - Manages memory allocation and garbage collection
  - Provides security and platform independence
  - Handles exception handling and thread management

**Interaction Flow**:
1. Developer writes Java source code (.java files)
2. JDK's compiler (javac) converts source to bytecode (.class files)
3. JRE loads the bytecode into the JVM
4. JVM interprets/compiles bytecode to native machine code
5. Application runs on the target platform

## Error vs. Exception

In Java, both Error and Exception are subclasses of Throwable, but they serve different purposes:

### Error
- **Definition**: Serious problems that applications should not attempt to catch
- **Characteristics**: Usually indicates system-level issues
- **Examples**: OutOfMemoryError, StackOverflowError, VirtualMachineError
- **Recovery**: Generally not recoverable; application should terminate
- **Handling**: Should not be caught in normal application code

### Exception
- **Definition**: Conditions that applications can reasonably catch and handle
- **Types**: 
  - **Checked Exceptions**: Must be handled or declared (IOException, SQLException)
  - **Unchecked Exceptions**: Runtime exceptions (NullPointerException, IllegalArgumentException)
- **Recovery**: Can often be handled gracefully
- **Handling**: Should be caught and handled appropriately

**Key Difference**: Errors indicate serious system problems, while Exceptions represent recoverable conditions that can be handled by the application.

## Enabling Assertions

Assertions are debugging aids that test assumptions in your code. They are disabled by default in Java.

### VM Argument
To enable assertions, use the `-ea` (enable assertions) VM argument:

```bash
# Enable assertions for all classes
java -ea edu.ccrm.cli.CCRMApp

# Enable assertions for specific package
java -ea:edu.ccrm... edu.ccrm.cli.CCRMApp

# Enable assertions for specific class
java -ea:edu.ccrm.domain.Student edu.ccrm.cli.CCRMApp
```

### Usage in Code
```java
// Simple assertion
assert condition : "Error message";

// Example
assert student.getId() > 0 : "Student ID must be positive";
```

**Note**: Assertions should only be used for debugging and testing, not for validating user input or handling runtime conditions.

## Syllabus Mapping

| Concept | Location (Class/Method) |
|---------|------------------------|
| **Inheritance** | `Person` abstract class → `Student`, `Instructor` classes |
| **Polymorphism** | `Person.getProfile()` overridden in `Student`, `Instructor`; `toString()` methods |
| **Abstraction** | `Person` abstract class with abstract `getProfile()` method |
| **Encapsulation** | Private fields with public getters/setters in all domain classes |
| **Singleton Pattern** | `AppConfig` class with private constructor and `getInstance()` method |
| **Builder Pattern** | `Course.Builder` nested class for constructing `Course` objects |
| **Custom Exception** | `DuplicateEnrollmentException`, `MaxCreditLimitExceededException` in util package |
| **Recursion** | `BackupService.calculateDirectorySizeRecursive()` method |
| **NIO.2 File I/O** | `ImportExportService` and `BackupService` using `java.nio.file.*` |
| **Lambda Expression** | Stream operations in `CourseService.searchCourses()` |
| **Stream API** | `CourseService` filtering, `ImportExportService` file processing |
| **Date/Time API** | `LocalDate`, `LocalDateTime` usage in domain classes and services |
| **Try-with-resources** | File operations in `ImportExportService` and `BackupService` |
| **Enhanced For Loop** | `CCRMApp.listAllStudents()` method |
| **Switch Statement** | Menu handling in `CCRMApp.main()` and sub-menu methods |
| **Jump Controls** | `continue` in `listAllStudents()`, labeled `break` in `listBackups()` |
| **Nested Class** | `Course.Builder` static nested class |
| **Enum with Methods** | `Grade` enum with constructor and `getGradePoint()` method |
| **Exception Handling** | Try-catch blocks in enrollment and file operations |
| **Collections Framework** | `List<>`, `ArrayList<>` usage throughout service classes |
| **Generics** | Generic type usage in collections and Optional |
| **Optional** | `findStudentById()`, `findCourseByCode()` return types |

---

## Project Structure

```
src/main/java/edu/ccrm/
├── cli/
│   └── CCRMApp.java                 # Main application with CLI
├── config/
│   └── AppConfig.java               # Singleton configuration
├── domain/
│   ├── Course.java                  # Course entity with Builder pattern
│   ├── Enrollment.java              # Enrollment entity
│   ├── Grade.java                   # Grade enum with grade points
│   ├── Instructor.java              # Instructor entity (extends Person)
│   ├── Person.java                  # Abstract base class
│   ├── Semester.java                # Semester enum
│   ├── Student.java                 # Student entity (extends Person)
│   └── StudentStatus.java           # Student status enum
├── io/
│   ├── BackupService.java           # Backup operations with recursion
│   └── ImportExportService.java     # Import/Export with NIO.2
├── service/
│   ├── CourseService.java           # Course management with Stream API
│   ├── EnrollmentService.java       # Enrollment management
│   ├── StudentService.java          # Student management
│   └── TranscriptService.java       # Transcript generation
└── util/
    ├── DuplicateEnrollmentException.java
    └── MaxCreditLimitExceededException.java
```

## Features

- **Student Management**: Add, update, search, and manage student records
- **Course Management**: Create courses using Builder pattern, search by various criteria
- **Enrollment System**: Enroll students with credit limit validation and duplicate checking
- **Transcript Generation**: Generate comprehensive or summary transcripts with GPA calculation
- **Data Import/Export**: CSV-based data import/export using NIO.2
- **Backup System**: Automated backup with recursive directory size calculation
- **Exception Handling**: Custom exceptions for business logic validation
- **Configuration Management**: Singleton configuration for application settings

## Usage

### Running the Application

1. **Compile the application**:
   ```bash
   cd src/main/java
   javac edu/ccrm/domain/*.java edu/ccrm/util/*.java edu/ccrm/config/*.java edu/ccrm/service/*.java edu/ccrm/io/*.java edu/ccrm/cli/*.java
   ```

2. **Run the application**:
   ```bash
   java -cp src/main/java edu.ccrm.cli.CCRMApp
   ```

3. **Run with assertions enabled**:
   ```bash
   java -ea -cp src/main/java edu.ccrm.cli.CCRMApp
   ```

### Sample Operations

#### Student Management
- **Add Student**: Enter student details (ID, name, email, registration number)
- **List Students**: View all active students in tabular format
- **Find Student**: Search by ID or registration number
- **Update Student**: Modify student information

#### Course Management
- **Add Course**: Create courses using the Builder pattern
- **List Courses**: View all available courses
- **Search Courses**: Filter by department or semester using Stream API

#### Enrollment Operations
- **Enroll Student**: Enroll students in courses with validation
- **Assign Grades**: Assign grades using the Grade enum (S, A, B, C, D, F)
- **Generate Transcripts**: Create official transcripts with GPA calculation

#### Data Operations
- **Export Data**: Generate CSV files for students and courses
- **Import Data**: Load data from CSV files in the `test-data` folder
- **Create Backups**: Generate timestamped backup directories
- **Calculate Sizes**: Use recursive methods to calculate directory sizes

### Sample Data Files

The `test-data` folder contains sample CSV files for testing import functionality:

#### students.csv Format:
```csv
ID,FullName,Email,RegNo,Status,RegistrationDate
1001,"Alice Johnson","alice.johnson@student.edu","2024001","ACTIVE","2024-01-15"
```

#### courses.csv Format:
```csv
CourseCode,Title,Credits,Department,Semester,InstructorID,InstructorName
"CS101","Introduction to Programming","3","Computer Science","FALL","1","Dr. John Smith"
```

### Sample Commands Walkthrough

1. **Start the application and explore the main menu**
2. **Add a new student**: Use menu option 1 → 1
3. **Create a course**: Use menu option 2 → 1 (demonstrates Builder pattern)
4. **Enroll student in course**: Use menu option 3 → 1 (demonstrates exception handling)
5. **Generate transcript**: Use menu option 6 → 1 (demonstrates polymorphism)
6. **Export data**: Use menu option 4 → 1 (demonstrates NIO.2 file operations)
7. **Create backup**: Use menu option 5 → 1 (demonstrates recursion and Date/Time API)

### Pre-loaded Sample Data

The application starts with sample data:
- **3 Students**: Alice Johnson, Bob Wilson, Carol Brown
- **3 Courses**: Introduction to Programming, Calculus II, Data Structures
- **Sample Enrollments**: Students enrolled in various courses with some grades assigned

This allows immediate testing of transcript generation and other features without manual data entry.

---

*Developed as part of Java programming coursework demonstrating object-oriented principles, design patterns, and modern Java features.*
