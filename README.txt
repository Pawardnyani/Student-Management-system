# Student Management System

A full-stack web application built with **Spring Boot** to manage student records efficiently. It features secure administrator authentication, RESTful CRUD operations, centralized exception handling, and a clean web dashboard.

---

## Key Features

* **Admin Authentication & Security:** Protected endpoints and role-based access control configured via Spring Security (`SecurityConfig`), with automatic initial admin seeding (`Datainitizer`).
* **Student CRUD Management:** Create, view, update, and delete student records through a RESTful API (`StudentController`).
* **Data Validation & DTO Pattern:** Uses Data Transfer Objects (`StudentRequest`) to validate incoming payloads and decouple API contracts from database entities.
* **Global Exception Handling:** Centralized error handling (`GlobalExcepeption`, `NotFound`) that returns clear, structured error responses.
* **Interactive Web Dashboard:** Responsive frontend built with HTML and CSS (`index.html`, `dashboard.html`, `style.css`) for managing records directly from the browser.

---

## Tech Stack

* **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA
* **Frontend:** HTML5, CSS3, JavaScript
* **Build Tool:** Apache Maven
* **Database:** *(Add your database here, e.g., MySQL / PostgreSQL / H2)*

---

## Project Structure

```text
src/main/java/com/stu/studentmanagementsystem/
├── connfig/       # Security rules & initial database seeding (SecurityConfig, Datainitizer)
├── controller/    # REST API endpoints (StudentController)
├── dto/           # Request & response data models (StudentRequest)
├── entity/        # JPA database entities (student, admin)
├── exception/     # Custom exceptions & global handler (GlobalExcepeption, NotFound)
├── rapo/          # Spring Data JPA repositories (studentRepo, adminRepo)
└── service/       # Business logic & admin validation (StudentService, AdminValidate)

src/main/resources/
├── static/        # Frontend UI files (index.html, dashboard.html, style.css)
└── application.properties  # Database & server configuration
```

---

## Getting Started

### Prerequisites
* **Java Development Kit (JDK)** 17 or higher *(verify version in `pom.xml`)*
* **Maven** (or use the included Maven Wrapper `./mvnw`)
* A running database instance *(if not using an in-memory database like H2)*

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd student-management-system
   ```

2. **Configure the database:**
   Update `src/main/resources/application.properties` with your database URL, username, and password:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/student_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Build and run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows, use `mvnw.cmd spring-boot:run`)*

4. **Access the application:**
   Open your browser and navigate to `http://localhost:8080`.
   * **Default Admin Login:** *(Check `Datainitizer.java` for the seeded username and password)*

---

## API Endpoints

*(Update the routes below to match `StudentController.java`)*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/students` | Retrieve all students |
| `GET` | `/api/students/{id}` | Retrieve a specific student by ID |
| `POST` | `/api/students` | Add a new student |
| `PUT` | `/api/students/{id}` | Update an existing student |
| `DELETE` | `/api/students/{id}` | Delete a student record |

---

## Future Improvements
* Add pagination, sorting, and search filters for large student lists.
* Implement JWT-based stateless authentication.
* Export student records to CSV/PDF reports.
