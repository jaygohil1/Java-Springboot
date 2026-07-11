# Employee Management REST API

A Spring Boot RESTful API developed to manage Employee records. This project demonstrates core web architecture by mapping HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) to handle standard CRUD operations using an in-memory database simulation (`ArrayList`). All endpoints have been successfully verified and tested via **Postman**.

---

## 📁 Package Architecture
The project is cleanly divided into specialized layers following the MVC design pattern:
* **`Controller`:** Handles HTTP requests, path variables, query parameters, and returns API responses.
* **`Entity`:** Defines the data blueprint models (e.g., `Employee`).
* **`DTO / Service / Repository`:** Scaffolding ready for future database persistence integration.

---

## 🛠️ Tech Stack
* **Language:** Java
* **Framework:** Spring Boot (Spring Web / Spring MVC)
* **Testing Client:** Postman
* **Build Automation:** Maven

---

## 📌 API Endpoints

All base URLs start with: `http://localhost:8080/employee`

| Method | Endpoint | Description | Request Body / Params |
| :--- | :--- | :--- | :--- |
| **GET** | `/welcome` | Server health-check / greeting | None |
| **POST** | `/register` | Adds a new employee | JSON Object (`Employee`) |
| **GET** | ` ` | Fetches all registered employees | None |
| **GET** | `/{id}` | Fetches a single employee by their ID | Path Variable (`id`) |
| **GET** | `/search` | Filters employee records by department | Query Param (`?department=...`) |
| **PUT** | `/{id}` | Updates details of an existing employee | Path Variable (`id`) + JSON Body |
| **DELETE** | `/{id}` | Removes an employee from the system | Path Variable (`id`) |

---

## 💡 Code Highlights Demonstrated
* **`@RestController` & `@RequestMapping`:** Exposing Java classes as web API endpoints.
* **`@RequestBody`:** Capturing and deserializing incoming JSON client data into Java objects.
* **`@PathVariable` & `@RequestParam`:** Handling dynamic URL routes and flexible search filtering parameters.

---

## 🏃 How to Run the App Locally

1. Clone the repository to your desktop machine:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)