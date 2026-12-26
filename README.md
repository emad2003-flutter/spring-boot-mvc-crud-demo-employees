# Employee Directory

A server-rendered employee management application built with **Spring Boot**, **Spring MVC**, **Thymeleaf**, **Spring Data JPA**, and **MySQL**. It provides a simple web interface for viewing and managing employee records.

## Features

- List employees with their first name, last name, and email
- Add a new employee
- Edit an existing employee
- Delete an employee with a confirmation prompt
- Persist employee data in MySQL through Spring Data JPA

## Screenshots

### Employee list

<img width="1667" height="508" alt="Employee directory list" src="https://github.com/user-attachments/assets/9dbb384e-94f0-4d65-867d-22a16a3d730e" />

### Add an employee

<img width="674" height="522" alt="Add employee form" src="https://github.com/user-attachments/assets/93c60a3e-39d8-4378-b6de-9cda1b7f3020" />

### Update an employee

<img width="733" height="546" alt="Update employee form" src="https://github.com/user-attachments/assets/8e849909-30e2-408f-85f3-0284689f431c" />

### Delete confirmation

<img width="1731" height="496" alt="Delete confirmation prompt" src="https://github.com/user-attachments/assets/f5cf7ad9-5783-4a03-b120-7c1752b25edb" />

## Technology stack

- Java 25
- Spring Boot 4.0.0
- Spring MVC
- Thymeleaf
- Spring Data JPA / Hibernate
- MySQL
- Maven Wrapper

## Prerequisites

- JDK 25
- MySQL Server
- Git (to clone the repository)

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/emad2003-flutter/spring-boot-mvc-crud-demo-employees.git
cd spring-boot-mvc-crud-demo-employees
```

### 2. Create the database and sample records

Run the included SQL script with your MySQL client:

```bash
mysql -u root -p < sql-scripts/employee-directory.sql
```

The script creates the `employee_directory` database and the `employee` table, then inserts sample employees. It drops and recreates the `employee` table each time it runs, so existing records in that table will be removed.

### 3. Configure the database connection

The default connection is set in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_directory
spring.datasource.username=springstudent
spring.datasource.password=springstudent
```

Create a MySQL account with these credentials, or change the username and password to match your local MySQL account. For example, create the configured account with sufficient access to the application database:

```sql
CREATE USER IF NOT EXISTS 'springstudent'@'localhost' IDENTIFIED BY 'springstudent';
GRANT ALL PRIVILEGES ON employee_directory.* TO 'springstudent'@'localhost';
FLUSH PRIVILEGES;
```

For a personal or production deployment, keep credentials outside source control and provide them through environment-specific configuration.

### 4. Start the application

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

Open [http://localhost:8080](http://localhost:8080) in your browser. The employee directory is available at `/employees/list`.

## Project structure

```text
spring-boot-mvc-crud-demo-employees/
├── .mvn/wrapper/                                  Maven Wrapper configuration
├── sql-scripts/
│   └── employee-directory.sql                     Creates the database/table and inserts sample employees
├── src/
│   ├── main/
│   │   ├── java/com/luv2code/springboot/thymeleafdemo/
│   │   │   ├── ThymeleafdemoApplication.java      Spring Boot application entry point
│   │   │   ├── aspect/
│   │   │   │   └── DemoLoggingAspect.java         Aspect for logging application method calls
│   │   │   ├── controller/
│   │   │   │   ├── DemoController.java            Demo route used by the hello-world page
│   │   │   │   └── EmployeeController.java        Handles employee list, add, update, save, and delete requests
│   │   │   ├── dao/
│   │   │   │   └── EmployeeRepository.java        Spring Data JPA repository for employee database operations
│   │   │   ├── entity/
│   │   │   │   └── Employee.java                  Employee entity mapped to the employee table
│   │   │   └── service/
│   │   │       ├── EmployeeService.java           Employee service operations contract
│   │   │       └── EmployeeServiceImpl.java       Implements employee operations using the repository
│   │   └── resources/
│   │       ├── application.properties             MySQL connection and Spring application settings
│   │       ├── static/
│   │       │   └── index.html                     Static welcome page served from the root URL
│   │       └── templates/
│   │           ├── employees/
│   │           │   ├── employee-form.html         Thymeleaf form for adding and editing employees
│   │           │   └── list-employees.html        Thymeleaf employee table and action buttons
│   │           └── helloworld.html                Demo page rendered by DemoController
│   └── test/java/com/luv2code/springboot/thymeleafdemo/
│       └── ThymeleafdemoApplicationTests.java     Spring application context test
├── .gitignore                                     Files excluded from Git, such as Maven build output
├── HELP.md                                        Spring Initializr help/reference file
├── mvnw                                           Maven Wrapper script for macOS/Linux
├── mvnw.cmd                                       Maven Wrapper script for Windows
└── pom.xml                                        Maven project metadata, dependencies, and build plugins
```

### How an employee request is handled

1. `EmployeeController` receives the browser request and selects a Thymeleaf page or redirects after saving/deleting.
2. `EmployeeService` defines the operations and `EmployeeServiceImpl` applies them for the controller.
3. `EmployeeRepository` reads or writes employee records through Spring Data JPA.
4. `Employee` maps the Java fields to columns in the MySQL `employee` table.
5. The templates in `resources/templates/employees/` render the employee list and add/update form.

## License

No license file is currently included in this repository. Contact the repository owner for permission to reuse or redistribute the project.
