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

![Employee directory list](docs/images/employee-list.png)

### Add an employee

![Add employee form](docs/images/add-employee.png)

### Update an employee

![Update employee form](docs/images/update-employee.png)

### Delete confirmation

![Delete confirmation prompt](docs/images/delete-confirmation.png)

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
src/main/java/                    Application, MVC controller, service, repository, and entity
src/main/resources/templates/     Thymeleaf employee list and form pages
src/main/resources/application.properties
sql-scripts/employee-directory.sql
```

## License

No license file is currently included in this repository. Contact the repository owner for permission to reuse or redistribute the project.
