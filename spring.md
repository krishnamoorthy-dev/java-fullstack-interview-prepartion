<div align="center">
 
# 🌱 Spring & Spring Boot
### Interview Questions and Answers
 
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
 
</div>
 
---
 
## 📚 Table of Contents
 
| Section | Topics |
| :--- | :--- |
| 🚀 **Getting Started** | [1. Why Spring?](#1-why-spring) · [2. Spring vs Spring Boot](#2-spring-vs-spring-boot) · [3. Spring Cloud](#3-what-is-spring-cloud) |
| 🧩 **Core Spring** | [4. Framework Architecture](#4-spring-framework-architecture) · [5. MVC Architecture](#5-spring-mvc-architecture) · [6. Scopes](#6-spring-scopes) · [7. Stereotype Annotations](#7-spring-stereotype-annotations) · [8. @SpringBootApplication](#8-explain-springbootapplication) |
| 🌐 **Web & REST** | [9. @Controller vs @RestController](#9-controller-vs-restcontroller) · [10. @RequestMapping vs @GetMapping](#10-requestmapping-vs-getmapping) · [11. @PutMapping vs @PatchMapping](#11-putmapping-vs-patchmapping) · [12. Request Annotations](#12-requestparam-vs-pathvariable-vs-requestbody) · [13. Global Exception Handling](#13-how-will-you-handle-exceptions-globally-in-spring-boot) |
| 🗄️ **Data & Transactions** | [14. Repositories](#14-crud-repository-vs-jpa-repository) · [15. ACID](#15-acid-properties) · [16. Rollback](#16-how-to-roll-back-changes-for-specific-exception) · [17. Isolation & Propagation](#17-transaction-isolation--propagation) · [18. Eager vs Lazy](#18-what-is-eager-vs-lazy-loading) · [19. N+1 Problem](#19-what-is-n1-problem) |
| ⚡ **Request Processing & Performance** | [20. HandlerInterceptor](#20-what-is-handlerinterceptor-in-spring-boot) · [21. Filter](#21-what-is-filter-in-spring-boot) · [22. Caching](#22-caching-in-spring-boot) |
 
---
 
# 🚀 Getting Started
 
## 1. Why Spring?
 
| Benefit | Details |
| :--- | :--- |
| 🔗 **Loosely coupled, testable code** | DI making classes easier to swap and mock. |
| 🧱 **Modular architecture** | Pick only the pieces you need—such as web, data access, and security. |
| ⚡ **Less boilerplate and faster setup** | Features like transaction management, data access abstractions, and Spring Boot auto-configuration remove repetitive setup so you can focus on business logic. |
 
## 2. Spring vs Spring Boot
 
| Feature | Spring Framework | Spring Boot |
| :--- | :--- | :--- |
| **Primary Goal** | Build loosely coupled Java applications using DI and IoC. | Rapidly develop standalone, production-ready Spring apps with minimal setup. |
| **Configuration** | **Manual**: Requires XML files or Java `@Configuration` classes. | **Automatic**: Uses `@SpringBootApplication` and auto-configuration based on classpath dependencies. |
| **Web Server** | **External**: Must package as a `WAR` and deploy manually to an external server (e.g., Apache Tomcat). | **Embedded**: Includes built-in servers (Tomcat, Jetty, or Undertow) to run immediately as a `JAR`. |
| **Dependencies** | Manually find, add, and manage compatible library versions. | Uses **Starter POMs** (e.g., `spring-boot-starter-web`) that bundle compatible libraries together. |
 
---
 
## 3. What is Spring Cloud?
 
Spring Cloud is a suite of tools built on top of Spring Boot that helps developers build and manage distributed systems and microservices. While Spring Boot focuses on building individual applications quickly, Spring Cloud provides ready-to-use patterns for connecting, configuring, and keeping many services resilient in a cloud environment.
 
### 📦 Modules
 
| Pattern | Tools |
| :--- | :--- |
| Service discovery | Eureka |
| Centralized configuration | Spring Cloud Config |
| API gateway | Spring Cloud Gateway MVC |
| Circuit breakers & resilience | Spring Cloud Circuit Breaker |
| Messaging & event-driven apps | Spring Cloud Stream, Spring Cloud Bus |
| Declarative clients & contract testing | Spring Cloud OpenFeign, Spring Cloud Contract |
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
# 🧩 Core Spring
 
## 4. Spring Framework Architecture
 
### 🔹 4.1 Core Container
 
#### Spring Core
Manages Java objects and their dependencies automatically.
 
- **IoC (Inversion of Control):** Manages the full lifecycle: creating, configuring, storing, and eventually destroying the objects (beans).
- **DI (Dependency Injection):** Finds the matching object created by the IoC container and passes it into the constructor (or setter/field) of the class that needs it.
 
#### Spring Bean
- The object created and managed by the Spring IoC Container.
 
#### Spring Context
The container that manages all Spring Beans and is responsible for creating beans, injecting dependencies, and providing beans whenever required.
 
> [!NOTE]
> - **`BeanFactory`:** The basic IoC container provided by Spring.
> - **`ApplicationContext`:** A more feature-rich container built on top of `BeanFactory`.
 
#### Spring Expression Language (SpEL)
A language used to evaluate expressions inside Spring applications.
 
**Example:** Load values from properties files using `@Value`:
 
```java
@Value("\${app.name}")
private String appName;
```
 
### 🔹 4.2 Data Access / Integration
- This layer is used to communicate with the database via JPA, Hibernate, or JDBC.
 
### 🔹 4.3 Web Layer
- This layer comprises spring-webmvc (Web-Servlet) modules to route incoming HTTP requests to specific controller classes.
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
## 5. Spring MVC Architecture
 
Spring MVC follows **Model–View–Controller**.
 
### 🔄 Request Flow
 
| Step | Flow |
| :---: | :--- |
| 1️⃣ | Request → `DispatcherServlet` |
| 2️⃣ | `DispatcherServlet` → `HandlerMapping` |
| 3️⃣ | `HandlerMapping` → `Controller` |
| 4️⃣ | `Controller` → `Service` → `Repository` |
| 5️⃣ | `Controller` returns Model + View |
| 6️⃣ | `ViewResolver` selects view |
| 7️⃣ | Response returned to client |
 
### 🧱 Components
 
`DispatcherServlet` · `Controllers` · `Models` · `Views` · `ViewResolver` · `HandlerMapping`
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
## 6. Spring Scopes
 
| Scope | Description |
| :--- | :--- |
| **singleton** | One instance per container |
| **prototype** | New instance every time requested |
| **request** | One instance per HTTP request |
| **session** | One instance per HTTP session |
| **application** | One instance per ServletContext |
| **websocket** | One instance per WebSocket session |
 
---
 
## 7. Spring Stereotype Annotations
 
| Annotation | Purpose |
| :--- | :--- |
| `@Component` | Generic Spring bean |
| `@Service` | Business logic |
| `@Repository` | Data access layer, exception translation |
| `@Controller` | Web MVC controller |
| `@RestController` | REST API controller |
 
---
 
## 8. Explain @SpringBootApplication
 
```text
@SpringBootApplication
 ├── @Configuration
 ├── @EnableAutoConfiguration
 └── @ComponentScan
```
 
> [!TIP]
> It marks the starting point of a Spring Boot application.
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
# 🌐 Web & REST
 
## 9. @Controller vs @RestController
 
| `@Controller` | `@RestController` |
| :--- | :--- |
| Returns HTML/JSP views | Returns JSON/XML |
| Uses ViewResolver | Sends response body directly |
| Requires `@ResponseBody` for JSON | Includes it automatically |
 
---
 
## 10. @RequestMapping vs @GetMapping
 
| `@RequestMapping` | `@GetMapping` |
| :--- | :--- |
| Generic, supports all HTTP methods | Short-hand for GET |
| Verbose when mapping GET | More readable |
 
---
 
## 11. @PutMapping vs @PatchMapping
 
| Annotation | Meaning |
| :--- | :--- |
| **`@PutMapping`** | Full update (replace entire entity) |
| **`@PatchMapping`** | Partial update (modify only specific fields) |
 
---
 
## 12. @RequestParam vs @PathVariable vs @RequestBody
 
| Annotation | Usage |
| :--- | :--- |
| **`@RequestParam`** | Query parameters (`?id=1`) |
| **`@PathVariable`** | Dynamic URI values (`/user/1`) |
| **`@RequestBody`** | Maps JSON body to a POJO |
 
---
 
## 13. How will you handle exceptions globally in Spring Boot?
 
Use **`@ControllerAdvice` + `@ExceptionHandler`**:
 
```java
@ControllerAdvice
public class GlobalExceptionHandler {
 
    @ExceptionHandler(Exception.class)
    public ResponseEntity<?> handleAll(Exception ex) {
        return ResponseEntity.badRequest().body(ex.getMessage());
    }
}
```
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
# 🗄️ Data & Transactions
 
## 14. CRUD Repository vs JPA Repository
 
| `CrudRepository` | `JpaRepository` |
| :--- | :--- |
| Basic CRUD only | CRUD + JPA features |
| `save()`, `findById()`, `delete()` | Pagination, Sorting, Batch |
| Limited | Richer API |
 
> [!NOTE]
> `JpaRepository` extends `CrudRepository`.
 
---
 
## 15. ACID Properties
 
| Property | Meaning |
| :--- | :--- |
| 🅰️ **Atomicity** | All or none |
| ✅ **Consistency** | Ensures valid data |
| 🔒 **Isolation** | Independent transactions |
| 💾 **Durability** | Persistent after commit |
 
---
 
## 16. How to roll back changes for specific exception?
 
```java
@Transactional(rollbackFor = CustomException.class)
public void execute() {
    // logic
}
```
 
---
 
## 17. Transaction Isolation & Propagation
 
<table>
<tr>
<th>Isolation Levels</th>
<th>Propagation Levels</th>
</tr>
<tr>
<td valign="top">
 
- `READ_UNCOMMITTED`
- `READ_COMMITTED`
- `REPEATABLE_READ`
- `SERIALIZABLE`
 
</td>
<td valign="top">
 
- `REQUIRED`
- `REQUIRES_NEW`
- `SUPPORTS`
- `NOT_SUPPORTED`
- `NEVER`
- `MANDATORY`
- `NESTED`
 
</td>
</tr>
</table>
 
---
 
## 18. What is Eager vs Lazy Loading?
 
| Type | Description |
| :--- | :--- |
| **Eager Loading** | Loads related entities immediately |
| **Lazy Loading** | Loads related entities only when accessed |
 
> [!TIP]
> Lazy is preferred for optimization.
 
---
 
## 19. What is N+1 Problem?
 
**Occurs when:**
 
- 1 query fetches parent data
- N additional queries fetch each child data
 
**Example:**
 
```sql
SELECT * FROM users;
SELECT * FROM orders WHERE user_id = 1;
SELECT * FROM orders WHERE user_id = 2;
...
```
 
**✅ Fixes:**
 
- `JOIN FETCH`
- `@EntityGraph`
- Batch fetching
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
# ⚡ Request Processing & Performance
 
## 20. What is HandlerInterceptor in Spring Boot?
 
Interceptor to pre/post process requests.
 
| Method | When it runs |
| :--- | :--- |
| `preHandle()` | Before controller |
| `postHandle()` | After controller |
| `afterCompletion()` | After request complete |
 
**Used for:**
 
- Logging
- Authentication
- Modifying request/response
 
---
 
## 21. What is Filter in Spring Boot?
 
A Servlet-level filter executes **before and after** request processing.
 
**Used for:**
 
- Logging
- Security
- CORS
- Request validation
 
> [!IMPORTANT]
> Executed **before DispatcherServlet**.
 
---
 
## 22. Caching in Spring Boot
 
### Enable caching
 
```java
@EnableCaching
@SpringBootApplication
public class App {}
```
 
### Add caching
 
```java
@Cacheable("users")
public User getUser(int id) { ... }
 
@CachePut("users")
public User updateUser(User u) { ... }
 
@CacheEvict("users")
public void deleteUser(int id) { }
```
 
### Supported cache providers
 
`ConcurrentMap` · `Redis` · `Caffeine` · `EhCache`
 
<p align="right"><a href="#-table-of-contents">⬆️ Back to top</a></p>
 
---
 
<div align="center">
 
⭐ **Happy Learning & Good Luck with Your Interview!** ⭐
 
</div>
 
