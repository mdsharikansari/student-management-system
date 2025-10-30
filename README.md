# Student Management System API

This is a RESTful API for a simple Student Management System, built with Spring Boot.

The primary focus of this project was to design and implement a **Many-to-Many (@ManyToMany)** database relationship. It allows you to create students and courses, and then enroll students into those courses.

---

## 🚀 Tech Stack

* **Java 17+**
* **Spring Boot**
* **Spring Web**
* **Spring Data JPA**
* **MySQL** (for persistent storage)
* **Lombok**
* **Maven**

---

## 🏁 How to Run Locally

### Prerequisites

* Java 17+ (JDK)
* IntelliJ IDEA
* MySQL Server (running locally)
* Postman (for testing)

### Setup

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/mdsharikansar/student-management-system.git](https://github.com/mdsharikansar/student-management-system.git)
    cd student-management-system
    ```

2.  **Create Your Database:**
    Open MySQL Workbench and run the following command:
    ```sql
    CREATE DATABASE student_db;
    ```

3.  **Create `application.properties`:**
    * This project's `application.properties` file is in the `.gitignore` for security.
    * In IntelliJ, go to `src/main/resources/` and create a new file named `application.properties`.
    * Paste the following code into it, adding your MySQL password:

    ```properties
    # MySQL Database Connection
    spring.datasource.url=jdbc:mysql://localhost:3306/student_db
    spring.datasource.username=root
    spring.datasource.password=YOUR_MYSQL_PASSWORD_HERE

    # JPA / Hibernate Settings 
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true
    ```

4.  **Run the Application:**
    Open the project in IntelliJ, let Maven build, and then run the `StudentManagementSystemApplication.java` file. The server will start on `http://localhost:8080`.

---

## ⚙️ API Endpoints

### Student Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/students` | Creates a new student. |
| `GET` | `/api/students` | Retrieves a list of all students. |

### Course Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/courses` | Creates a new course. |
| `GET` | `/api/courses` | Retrieves a list of all courses. |
| `POST` | `/api/courses/{courseId}/enroll/{studentId}` | Enrolls a student in a course. |

### Example Bodies

**`POST /api/students`**
```json
{
    "firstName": "Md Sharik",
    "lastName": "Ansari",
    "email": "sharik@gmail.com"
}