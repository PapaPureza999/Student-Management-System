

# Student Management System

A simple **Student Management System** built with **Spring Boot** and **Spring MVC (Thymeleaf)**.
This project demonstrates a typical CRUD application for managing student records.

---

## Features

* Add new students
* View all students
* Update existing student details
* Delete student records
* Layered architecture:

  * **Entity** → Student model
  * **Repository** → Data access layer
  * **Service** → Business logic
  * **Controller** → Handles requests & responses

---

## Tech Stack

* Java (Spring Boot, Spring MVC)
* Maven (Maven Wrapper included: `mvnw`, `mvnw.cmd`)
* Thymeleaf (HTML templates)
* HTML, CSS (Bootstrap for styling)
* Database: H2 / MySQL (configure in `application.properties`)

---

## Project Structure

```
.
├── pom.xml
├── mvnw / mvnw.cmd
├── src
│   ├── main
│   │   ├── java/dev/StudentManagementSystem
│   │   │   ├── StudentManagementSystemApplication.java   # Entry point
│   │   │   ├── controller/Controller.java                # MVC Controller
│   │   │   ├── service/                                  # Business logic
│   │   │   ├── entity/                                   # Student entity
│   │   │   └── repository/                               # Data access
│   │   └── resources/
│   │       ├── templates/ (Thymeleaf HTML files)
│   │       └── static/ (CSS, JS, images)
│   └── test/  # Unit tests
```

---

## Getting Started

### Prerequisites

* Java 11+
* Git
* (Optional) Database (H2/MySQL/Postgres)

### Run with Maven Wrapper

Clone the repository:

```bash
git clone https://github.com/PapaPureza999/Student-Management-System.git
cd Student-Management-System
```

Run the app:

```bash
./mvnw spring-boot:run     # Linux / macOS
mvnw.cmd spring-boot:run   # Windows
```

### Build & Run JAR

```bash
./mvnw clean package
java -jar target/<artifactId>-<version>.jar
```

---

## Usage (Common Endpoints)

* `GET /` or `GET /students` → Show all students
* `GET /students/new` → Add student form
* `POST /students` → Save new student
* `GET /students/edit/{id}` → Edit student
* `POST /students/{id}` → Update student
* `GET /students/delete/{id}` → Delete student


---

## Contributing

1. Fork this repo
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Added new feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## Contact

* GitHub: [PapaPureza999](https://github.com/PapaPureza999)
* LinkedIn: [Pranjal](https://www.linkedin.com/in/pranjal-b67246207/)
