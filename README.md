# Product REST API with Spring Boot

Exercise 16, Task 2 (parts A–H): *First two Spring Framework apps*

Vistula University · Java Programming · mgr inż. Dominik Bielecki

---

## 1. Overview

This project is a small backend application that manages a list of products through a REST API. There is no front-end: clients talk to the application by sending HTTP requests with JSON data, and the application answers with JSON and an HTTP status code.

The project was built step by step, following the assignment:

| Part | What was added |
|---|---|
| 2.A | Project structure (controller, service, repository, mapper, DTOs) and the first endpoint: **POST** |
| 2.B | Swagger UI / OpenAPI documentation |
| 2.C | **GET** a product by its ID |
| 2.D | Custom exception and error handler (`404` with a clear message instead of `500`) |
| 2.E | **PUT** to update a product |
| 2.F | **GET** all products and **DELETE** |
| 2.G | Real database: H2 + Spring Data JPA / Hibernate |
| 2.H | Final tests in Swagger UI and H2 Console |

---

## 2. Tech Stack

| Tool | Version | Role |
|---|---|---|
| Java (JDK) | 17 (target) | Programming language |
| Spring Boot | 4.2.0 | Application framework |
| Spring Web MVC | from Spring Boot | REST controllers |
| Spring Data JPA + Hibernate | from Spring Boot | Database access |
| H2 Database | from Spring Boot | In-memory SQL database |
| springdoc-openapi-starter-webmvc-ui | 3.2.0 | Swagger UI (the 3.x line is the one built for Spring Boot 4) |
| Spring Boot DevTools | from Spring Boot | Automatic restart during development |
| Maven Wrapper | Maven 3.9.11 | Build tool, no separate Maven install needed |
| IntelliJ IDEA Community | – | IDE |

The project was generated with [Spring Initializr](https://start.spring.io) (Maven, Java, Jar packaging) with the dependencies Spring Web, H2 Database, Spring Data JPA and Spring Boot DevTools. Swagger was added to `pom.xml` by hand in part 2.B.

---

## 3. How to Run

**Requirements:** JDK 17 or newer and an internet connection for the first run (Maven downloads the dependencies).

**Option A: IntelliJ IDEA**
1. `File → Open` and select the `first-rest-api-spring` folder.
2. Wait until Maven finishes loading. In the Maven panel, use **Reload** if needed.
3. Open `FirstRestApiSpringApplication` and click **Run ▶**.
4. Wait for `Started FirstRestApiSpringApplication` in the Run console.

**Option B: terminal (Windows)**, from the project folder:
```powershell
.\mvnw.cmd spring-boot:run
```
Stop the application with `Ctrl + C`.

The application runs on **http://localhost:8080**.

| Page | Address |
|---|---|
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| OpenAPI (JSON) | http://localhost:8080/v3/api-docs |
| H2 Console | http://localhost:8080/console |

---

## 4. Project Structure

```text
src/main/java/pl/edu/vistula/firstrestapispring/
├── FirstRestApiSpringApplication.java    ← start class + @OpenAPIDefinition
├── product/
│   ├── api/
│   │   ├── ProductController.java        ← receives HTTP requests
│   │   ├── request/
│   │   │   ├── ProductRequest.java       ← JSON body for POST
│   │   │   └── UpdateProductRequest.java ← JSON body for PUT
│   │   └── response/
│   │       └── ProductResponse.java      ← JSON sent back to the client
│   ├── domain/
│   │   └── Product.java                  ← JPA entity = table PRODUCTS
│   ├── repository/
│   │   └── ProductRepository.java        ← extends JpaRepository
│   ├── service/
│   │   └── ProductService.java           ← business logic
│   └── support/
│       ├── ProductMapper.java            ← converts Request ↔ Product ↔ Response
│       ├── ProductExceptionSupplier.java ← creates the "not found" exception
│       ├── ProductExceptionAdvisor.java  ← turns the exception into a 404 response
│       └── exception/
│           └── ProductNotFoundException.java
└── shared/
    └── api/response/
        └── ErrorMessageResponse.java     ← common error format {"message": "..."}
```

`shared` sits next to `product` and not inside it, so other features could reuse the same error format later.

---

## 5. How a Request Travels Through the Code

```text
Client (Swagger UI)
   │  HTTP request + JSON
   ▼
ProductController     reads the URL / body (@PathVariable, @RequestBody)
   ▼
ProductService        decides what to do, throws ProductNotFoundException if needed
   ▼
ProductMapper         ProductRequest → Product
   ▼
ProductRepository     save / findById / findAll / deleteById  →  H2 database
   ▼
ProductMapper         Product → ProductResponse
   ▼
ProductController     wraps the result in ResponseEntity with the right status code
   │
   ▼
Client receives JSON + status (201 / 200 / 204 / 404)
```

The classes are connected with **constructor-based dependency injection**: Spring creates the repository, mapper and service objects (they are marked with `@Repository`, `@Component` and `@Service`) and passes them into the constructors that need them. No class creates its dependencies with `new`.

---

## 6. API Endpoints

Base path: **`/api/v1/products`**

| Method | Path | What it does | Success |
|---|---|---|---|
| `POST` | `/api/v1/products` | Create a new product | `201 Created` |
| `GET` | `/api/v1/products/{id}` | Get one product | `200 OK` |
| `GET` | `/api/v1/products` | Get all products | `200 OK` |
| `PUT` | `/api/v1/products/{id}` | Change a product's name | `200 OK` |
| `DELETE` | `/api/v1/products/{id}` | Delete a product | `204 No Content` |

**Create (POST)**: request body
```json
{ "name": "Hyundai Palisade" }
```
response `201`
```json
{ "id": 1, "name": "Hyundai Palisade" }
```

**Update (PUT `/api/v1/products/2`)**: request body
```json
{ "name": "Toyota GR86", "id": 2 }
```
The product that gets updated is chosen by the **ID in the URL**. Only the name is changed.

**Get all (GET)** returns a JSON array, or `[]` when the table is empty. This is not treated as an error.

**Delete (DELETE)** returns `204` with no body, because there is nothing left to send back.

---

## 7. Error Handling

If a client asks for a product that does not exist (GET, PUT or DELETE with an unknown ID), the service throws `ProductNotFoundException`. `ProductExceptionAdvisor` (`@ControllerAdvice`) catches it and returns:

`404 Not Found`
```json
{ "message": "Product with 3 not found" }
```

**Before part 2.D**, the same situation returned `500 Internal Server Error` with a long Java stack trace in the response. That was wrong in two ways: the client could not tell that the product was simply missing, and the response exposed internal details of the server. The advisor also writes the error to the application log with `LOG.error(...)`, so the developer still sees the full details in the console.

---

## 8. Database (H2)

`src/main/resources/application.properties`:
```properties
spring.application.name=first-rest-api-spring

spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb

logging.level.org.hibernate.SQL=DEBUG
```

- `jdbc:h2:mem:testdb`: the database lives **in memory**. All data is lost when the application stops, which is fine for learning and testing.
- `logging.level.org.hibernate.SQL=DEBUG`: every SQL command that Hibernate runs (`insert`, `update`, `delete`, `select`) is printed in the Run console.

`Product` is mapped to a table with three annotations:
- `@Entity(name = "products")`: the class becomes the table `PRODUCTS`
- `@Id`: `id` is the primary key
- `@GeneratedValue`: the database creates the ID automatically

Hibernate also needs an empty constructor `public Product() {}` to build objects from table rows.

**H2 Console login:** JDBC URL `jdbc:h2:mem:testdb`, user `sa`, password empty. Then run:
```sql
SELECT * FROM PRODUCTS;
```

### Why does the empty `ProductRepository` work? (question from slide 62)

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> { }
```

The interface has no methods of its own, but `ProductService` still calls `save`, `findById`, `findAll` and `deleteById`:

1. These methods are **declared in `JpaRepository`**, and `ProductRepository` inherits them by extending it.
2. `<Product, Long>` tells Spring which entity the repository manages and the type of its primary key.
3. When the application starts, **Spring Data JPA generates the implementation automatically** (a proxy class) and injects it into `ProductService`. Hibernate then turns each call into SQL.

In part 2.A the repository was written by hand: a `HashMap` played the role of the database, and a `counter` gave each product its ID. After part 2.G, both jobs are done by JPA/Hibernate and H2.

---

## 9. Testing

Testing was done **manually** with Swagger UI and checked in H2 Console. No automated tests were added. The application was restarted first, so the database started empty.

| # | Action | Expected | Result |
|---|---|---|---|
| 1 | POST `Hyundai Palisade`, `Toyota 86`, `Subaru BRZ` | `201`, IDs 1, 2, 3 | ✅ |
| 2 | GET all | `200`, 3 cars | ✅ |
| 3 | GET by ID 1 | `200`, Hyundai Palisade | ✅ |
| 4 | PUT ID 2: `Toyota 86` → `Toyota GR86` | `200`, same ID | ✅ |
| 5 | DELETE ID 3 (`Subaru BRZ`) | `204`, no body | ✅ |
| 6 | GET ID 3 again | `404` + message | ✅ |
| 7 | `SELECT * FROM PRODUCTS` | Hyundai Palisade, Toyota GR86 | ✅ |

### Screenshots

**Swagger UI: all endpoints**
![Swagger UI with all five endpoints](01-swagger-overview.png)

**POST: product created (201)**
![POST returns 201 Created](02-post-create.png)

**GET all: list of products (200)**
![GET all returns 200 with three cars](03-get-all.png)

**GET by ID (200)**
![GET by ID returns one product](04-get-by-id.png)

**PUT: Toyota 86 renamed to Toyota GR86, same ID (200)**
![PUT returns the updated product](05-put-update.png)

**DELETE Subaru BRZ (204, no body)**
![DELETE returns 204 No Content](06-delete.png)

**GET the deleted car, ID 3 (404)**
![GET after delete returns 404 with a message](07-get-not-found.png)

**H2 Console: login settings**
![H2 Console login with jdbc:h2:mem:testdb](08-h2-login.png)

**H2 Console: final table (Hyundai Palisade, Toyota GR86)**
![SELECT * FROM PRODUCTS shows the remaining rows](09-h2-select.png)

**Run console: Hibernate SQL log**
![SQL statements printed by Hibernate](10-sql-log.png)

---

## 10. Problems I Ran Into

| Problem | Cause | Solution |
|---|---|---|
| Maven sync failed with `org/apache/maven/project/ProjectUtils` | The Maven Wrapper generated by Initializr used Maven **3.10.3**, which my IntelliJ version could not load | Changed `distributionUrl` in `.mvn/wrapper/maven-wrapper.properties` to Maven **3.9.11** |
| `id` missing from the JSON response | `ProductResponse` had no `getId()` method, and Jackson only writes fields that have getters | Added `getId()` |
| Risk of `400 Bad Request` when reading JSON into the request classes | Jackson must know which JSON field belongs to which constructor parameter | Added `@JsonProperty("name")` / `@JsonProperty("id")` next to `@JsonCreator` |
| `404` for a product that "should" exist | IDs now come from the database, and data is lost when DevTools restarts the app | Checked real IDs with GET all before PUT / DELETE |

---

## 11. What I Learned

- How a Spring Boot REST API is split into layers: controller, service, repository, mapper and DTOs.
- How Spring connects classes with dependency injection.
- Which HTTP status code fits each operation (`201`, `200`, `204`, `404`) and why `500` is the wrong answer for missing data.
- How `@ControllerAdvice` gives every error the same clear JSON format.
- How JPA/Hibernate maps a Java class to a database table, and why an empty `JpaRepository` interface is enough.
- How to test an API with Swagger UI and check the results directly in the database.

---

## Author

**Bryan Muhammad Fikar Soekotjo**
Student ID: 76991 · Vistula University, Warsaw
Course: Java Programming · Exercise 16, Task 2
