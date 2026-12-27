### Java Spring Boot Interview Questions and Answers – Complete Guide

This guide covers Spring Boot fundamentals, IoC, Dependency Injection, REST APIs, Spring MVC, Spring Data JPA, Hibernate, Spring Security, JWT, Microservices, Transactions, Testing and scenario-based questions.

Designed for fresher and entry-level Java Backend Developer interviews, including Java + Spring Boot roles.

### 1\. Spring Framework and Spring Boot Fundamentals

1\. What is Spring Framework?

Spring is a Java framework used to develop enterprise applications.

It provides:

* Dependency Injection

* Inversion of Control

* Spring MVC

* Spring Security

* Transaction Management

* Data Access Integration

2\. What is Spring Boot?

Spring Boot is built on top of the Spring Framework. It simplifies application development by providing:

* Auto-configuration

* Starter dependencies

* Embedded servers

* Production-ready features

* Minimal XML configuration

3\. Difference between Spring and Spring Boot?

| Spring                               | Spring Boot                 |
| ------------------------------------ | --------------------------- |
| Requires more configuration          | Provides auto-configuration |
| Server configuration may be external | Embedded server available   |
| Dependencies configured individually | Starter dependencies        |
| More setup                           | Faster development          |

4\. What is auto-configuration?

Spring Boot automatically configures beans based on:

* Dependencies available in classpath

* Existing beans

* Application configuration

* Conditional annotations

Example:

If Spring Boot detects Spring MVC dependencies, it configures relevant web infrastructure.

5\. What is @SpringBootApplication?

It is the main annotation used to start a Spring Boot application.

It combines three annotations:

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

Example:

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(
            MyApplication.class, args
        );
    }
}
```

6\. What are Spring Boot starters?

Starters are dependency bundles that simplify dependency management.

Examples:

| Starter                        | Purpose             |
| ------------------------------ | ------------------- |
| spring-boot-starter-web        | REST APIs and MVC   |
| spring-boot-starter-data-jpa   | Database operations |
| spring-boot-starter-security   | Security            |
| spring-boot-starter-validation | Validation          |
| spring-boot-starter-test       | Testing             |
| spring-boot-starter-actuator   | Monitoring          |

7\. What is an embedded server?

Spring Boot can run an application with an embedded server.

Common servers:

* Tomcat

* Jetty

* Undertow

By default, the Spring Boot web starter uses Tomcat.

8\. What is Spring Initializr?

A web-based tool used to generate Spring Boot project structures and dependencies.

Website: [Spring Initializr](https://start.spring.io/?utm_source=chatgpt.com)

9\. What is application.properties?

A configuration file used to configure Spring Boot applications.

```properties
server.port=8081

spring.application.name=user-service

spring.datasource.url=jdbc:postgresql://localhost:5432/testdb
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
```

10\. Difference between application.properties and application.yml?

Both configure Spring Boot applications.

Properties:

```properties
server.port=8080
spring.application.name=user-service
```

YAML:

```yaml
server:
  port: 8080

spring:
  application:
    name: user-service
```

### 2\. IoC and Dependency Injection

11\. What is IoC (Inversion of Control)?

IoC means transferring object creation and dependency management from the developer to the Spring container.

Without Spring:

```java
UserService service = new UserService();
```

With Spring:

Spring creates and manages the object.

12\. What is Dependency Injection?

Dependency Injection is a design pattern where an object's dependencies are provided externally instead of creating them inside the class.

Example:

```java
@Service
class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

Spring automatically injects the repository bean.

13\. What are the types of Dependency Injection?

* Constructor Injection

* Setter Injection

* Field Injection

Constructor injection is generally preferred because it supports immutability and makes dependencies explicit.

14\. Difference between @Component, @Service and @Repository?

| Annotation      | Purpose               |
| --------------- | --------------------- |
| @Component      | Generic Spring bean   |
| @Service        | Business logic layer  |
| @Repository     | Database access layer |
| @Controller     | MVC controller        |
| @RestController | REST API controller   |

15\. What is a Spring Bean?

An object managed by the Spring IoC container.

16\. What is ApplicationContext?

ApplicationContext is the Spring IoC container responsible for managing beans, dependency injection, events and other application infrastructure.

17\. What is BeanFactory?

BeanFactory is the basic Spring IoC container interface.

ApplicationContext provides additional enterprise application features and is commonly used in Spring Boot.

18\. What are bean scopes?

| Scope       | Description                                      |
| ----------- | ------------------------------------------------ |
| singleton   | One bean instance per container                  |
| prototype   | New instance for each request from the container |
| request     | One instance per HTTP request                    |
| session     | One instance per HTTP session                    |
| application | One instance per ServletContext                  |
| websocket   | One instance per WebSocket session               |

Singleton is the default scope.

19\. What is @Qualifier?

Used to select a specific bean when multiple beans have the same type.

```java
@Autowired
@Qualifier("emailService")
private NotificationService service;
```

20\. What is @Primary?

Specifies the preferred bean when multiple beans of the same type are available for injection.

### 3\. Spring MVC and REST API

21\. What is REST API?

REST stands for Representational State Transfer.

It is an architectural style for communication between applications over HTTP.

Common HTTP methods:

| Method | Purpose                   |
| ------ | ------------------------- |
| GET    | Retrieve data             |
| POST   | Create data               |
| PUT    | Replace/update resource   |
| PATCH  | Partially update resource |
| DELETE | Delete resource           |

22\. What is @RestController?

It combines:

```java
@Controller
@ResponseBody
```

It is used to create REST APIs that return response data directly.

23\. Difference between @Controller and @RestController?

| @Controller               | @RestController                  |
| ------------------------- | -------------------------------- |
| Used mainly for MVC views | Used for REST APIs               |
| Returns views by default  | Returns response data by default |
| Can use @ResponseBody     | Includes @ResponseBody           |

24\. What is @RequestMapping?

Maps HTTP requests to controller methods or classes.

```java
@RequestMapping("/api/users")
@RestController
class UserController {
}
```

25\. Difference between @GetMapping and @PostMapping?

* `@GetMapping`: Handles HTTP GET requests.

* `@PostMapping`: Handles HTTP POST requests.

26\. What is @PathVariable?

Extracts values from URL paths.

```java
@GetMapping("/users/{id}")
public String getUser(@PathVariable Long id) {
    return "User ID: " + id;
}
```

Request:

```http
GET /users/10
```

27\. What is @RequestParam?

Extracts query parameters.

```java
@GetMapping("/users")
public String getUser(
    @RequestParam String name
) {
    return name;
}
```

Request:

```http
GET /users?name=Pavan
```

28\. Difference between @PathVariable and @RequestParam?

| PathVariable        | RequestParam              |
| ------------------- | ------------------------- |
| Part of URL path    | Query parameter           |
| /users/10           | /users?id=10              |
| Identifies resource | Filters or modifies query |

29\. What is @RequestBody?

Converts incoming JSON request data into a Java object using an HTTP message converter.

```java
@PostMapping("/users")
public String createUser(
    @RequestBody User user
) {
    return user.getName();
}
```

30\. What is ResponseEntity?

It represents the complete HTTP response, including:

* Status code

* Headers

* Response body

```java
@GetMapping("/{id}")
public ResponseEntity<String> getUser() {
    return ResponseEntity.ok("User found");
}
```

31\. What are common HTTP status codes?

| Status | Meaning               |
| ------ | --------------------- |
| 200    | OK                    |
| 201    | Created               |
| 204    | No Content            |
| 400    | Bad Request           |
| 401    | Unauthorized          |
| 403    | Forbidden             |
| 404    | Not Found             |
| 409    | Conflict              |
| 500    | Internal Server Error |
| 503    | Service Unavailable   |

32\. What is content negotiation?

It determines the response representation based on request headers such as `Accept`.

For example, an API may support JSON and XML.

33\. What is CORS?

Cross-Origin Resource Sharing controls whether browsers can allow requests from a different origin.

```java
@CrossOrigin(origins = "http://localhost:3000")
@RestController
class UserController {
}
```

34\. What is @RequestHeader?

Extracts HTTP request headers.

```java
@GetMapping("/profile")
public String profile(
    @RequestHeader("Authorization") String token
) {
    return "Received token";
}
```

35\. What is pagination?

Retrieving data in smaller pages instead of returning all database records at once.

Spring Data example:

```java
Page<User> users =
    repository.findAll(
        PageRequest.of(0, 10)
    );
```

### 4\. Spring Data JPA and Hibernate

36\. What is JPA?

JPA stands for Java Persistence API (now Jakarta Persistence).

It is a specification for object-relational mapping and database persistence.

37\. What is Hibernate?

Hibernate is an ORM framework and one of the most popular implementations of JPA.

38\. Difference between JPA and Hibernate?

| JPA                      | Hibernate                       |
| ------------------------ | ------------------------------- |
| Specification            | Implementation                  |
| Defines persistence APIs | Implements persistence behavior |
| Defines entity mapping   | Provides ORM functionality      |

39\. What is ORM?

Object Relational Mapping maps Java objects to database tables.

Example:

Java class:

```java
@Entity
class User {
    @Id
    private Long id;

    private String name;
}
```

Database table:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);
```

40\. What is @Entity?

Marks a Java class as a persistent entity mapped to a database table.

41\. What is @Id?

Specifies the primary key of an entity.

42\. What is @GeneratedValue?

Defines how primary key values are generated.

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

43\. What is JpaRepository?

An interface that provides ready-made database operations.

```java
public interface UserRepository
        extends JpaRepository<User, Long> {
}
```

Common methods:

* save()

* findById()

* findAll()

* deleteById()

* existsById()

* count()

44\. Difference between CrudRepository and JpaRepository?

| CrudRepository                | JpaRepository                                                                                |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| Basic CRUD operations         | CRUD plus JPA-specific features                                                              |
| Smaller API                   | Extends ListCrudRepository and ListPagingAndSortingRepository in modern Spring Data versions |
| No JPA-specific flush methods | Provides flush and batch-related methods                                                     |

45\. What is @Query?

Used to define custom repository queries.

```java
@Query("SELECT u FROM User u WHERE u.name = :name")
List<User> findByName(
    @Param("name") String name
);
```

46\. Difference between JPQL and native SQL?

| JPQL                        | Native SQL                     |
| --------------------------- | ------------------------------ |
| Uses entity names           | Uses database table names      |
| Uses Java entity properties | Uses SQL columns               |
| Database abstraction        | Database-specific SQL possible |

47\. What are entity relationships?

Four common JPA relationships:

* @OneToOne

* @OneToMany

* @ManyToOne

* @ManyToMany

Example:

```java
@Entity
class Department {

    @OneToMany(mappedBy = "department")
    private List<Employee> employees;
}
```

48\. What is FetchType.LAZY and EAGER?

| LAZY                                | EAGER                                  |
| ----------------------------------- | -------------------------------------- |
| Loads associated data when accessed | Loads associated data eagerly          |
| Can reduce unnecessary queries      | May load unnecessary data              |
| Common for collections              | Default for many-to-one and one-to-one |

49\. What is N+1 query problem?

When one query loads parent records and then additional queries load related records individually.

Example:

* One query loads 100 employees.

* 100 additional queries load their departments.

Solutions:

* JOIN FETCH

* EntityGraph

* Batch fetching

* DTO projections

50\. What is EntityManager?

JPA interface responsible for managing entity lifecycle and persistence operations.

### 5\. Spring Validation and Exception Handling

51\. What is Bean Validation?

It validates Java object fields using constraints.

```java
public class UserRequest {

    @NotBlank
    private String name;

    @Email
    private String email;

    @Min(18)
    private int age;
}
```

52\. What is @Valid?

Triggers validation of an incoming object.

```java
@PostMapping("/users")
public ResponseEntity<?> createUser(
    @Valid @RequestBody UserRequest request
) {
    return ResponseEntity.ok(request);
}
```

53\. What is @ControllerAdvice?

Provides centralized handling of exceptions and other controller-related concerns.

54\. What is @ExceptionHandler?

Handles specific exceptions in controller methods or controller advice.

```java
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(
        UserNotFoundException.class
    )
    public ResponseEntity<String> handle(
        UserNotFoundException ex
    ) {
        return ResponseEntity
            .status(404)
            .body(ex.getMessage());
    }
}
```

55\. Why use global exception handling?

* Avoid duplicate try-catch blocks.

* Maintain consistent error responses.

* Centralize exception management.

* Improve API maintainability.

### 6\. Spring Security and JWT

56\. What is Spring Security?

A framework for securing Java applications through authentication, authorization and other security protections.

57\. Difference between authentication and authorization?

| Authentication    | Authorization            |
| ----------------- | ------------------------ |
| Verifies identity | Checks permissions       |
| Who are you?      | What can you access?     |
| Login             | Role/permission checking |

58\. What is JWT?

JWT stands for JSON Web Token.

It is a compact token format commonly used for authentication and authorization.

JWT has three parts:

* Header

* Payload

* Signature

![Mastering Modern Authentication: Cookies, Sessions, JWT, and PASETO](https://images.openai.com/static-rsc-4/YO8ELSMgsDO5edJ4asZ4Rndh3mJ04415igZDc5vZlSujY4NIaPgd-JW__EY0zW_7CQA6cGcM2qFYgLcJJNDqg9tYu0XzQZINhQnGEOrIcnRm2GcwiF2H-O0kvezZ9rOu08_5fhCqZrxjC6ztpVtgijqLyZMbRD0cxWJbHJOR_aLGM536FjyodYH7qPP3A-nS?purpose=fullsize)

59\. How does JWT authentication work?

* User submits username and password.

* Backend validates credentials.

* Server creates and signs a JWT.

* Client stores the token securely.

* Client sends the token with subsequent requests.

* Backend validates the token and authorizes access.

60\. What is SecurityFilterChain?

Defines the security filters and authorization rules for incoming HTTP requests.

```java
@Bean
SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    return http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/auth/**").permitAll()
            .anyRequest().authenticated()
        )
        .build();
}
```

This is a simplified stateless/API-style configuration; production security should also configure appropriate CSRF protection, authentication mechanisms and token validation.

61\. What is PasswordEncoder?

Used to hash passwords before storing them.

Example:

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

62\. What is BCrypt?

A password-hashing algorithm designed to make password guessing computationally expensive.

63\. What is CSRF?

Cross-Site Request Forgery is an attack where a malicious site tricks a user's browser into making an unwanted authenticated request.

64\. What is CORS vs CSRF?

* CORS: Browser policy controlling cross-origin requests.

* CSRF: Attack that abuses an authenticated user's browser session.

### 7\. Spring Boot Transactions

65\. What is a transaction?

A transaction is a group of database operations treated as one logical unit.

66\. What is @Transactional?

Defines transaction boundaries.

```java
@Service
class TransferService {

    @Transactional
    public void transfer() {
        // Debit account
        // Credit account
    }
}
```

If an applicable unchecked exception occurs, Spring normally rolls back the transaction.

67\. What are ACID properties?

| Property    | Meaning                                |
| ----------- | -------------------------------------- |
| Atomicity   | All operations succeed or none         |
| Consistency | Data remains valid                     |
| Isolation   | Concurrent transactions are controlled |
| Durability  | Committed data persists                |

68\. What are transaction propagation types?

| Propagation   | Meaning                                             |
| ------------- | --------------------------------------------------- |
| REQUIRED      | Joins existing transaction or creates one           |
| REQUIRES_NEW  | Suspends existing transaction and creates a new one |
| SUPPORTS      | Uses existing transaction if available              |
| NOT_SUPPORTED | Executes without transaction                        |
| MANDATORY     | Requires an existing transaction                    |
| NEVER         | Throws an exception if a transaction exists         |
| NESTED        | Uses nested transaction semantics when supported    |

69\. What is transaction isolation?

Controls how concurrent database transactions interact.

Common levels:

* READ_UNCOMMITTED

* READ_COMMITTED

* REPEATABLE_READ

* SERIALIZABLE

70\. Does @Transactional work on private methods?

In Spring's standard proxy-based transaction management, private methods are not intercepted for transaction advice.

Self-invocation can also bypass proxy-based transaction handling.

### 8\. Microservices and Spring Cloud

71\. What are microservices?

An architectural approach where an application is divided into independently deployable services.

Example:

![Auditing in Microservices. In software, auditing means tracking… | by Venkatchinta | Medium](https://images.openai.com/static-rsc-4/wzbL0tvzaH5AQkOTL7RMSXULj_-Wca0sxJ9NeInPUyVSy-iDiu5PpbCpK92xlXk_eY5fAgt3-tlhgH98QU3YtepLheEE3Vdm8fndnKw4faZbmPOjB7eelHFPdv0MK04zSK59QKLLA_VarB-JHuULEp9VIJe4LU0cWVzLaB9N6QdACHldRfK7qXQXt4T7IKqD?purpose=fullsize)

72\. Difference between monolithic and microservices architecture?

| Monolithic                     | Microservices                    |
| ------------------------------ | -------------------------------- |
| One application                | Multiple services                |
| Usually one deployment unit    | Independent deployment units     |
| Simpler initial setup          | More operational complexity      |
| Scaling often application-wide | Services can scale independently |

73\. What is API Gateway?

A central entry point for client requests to multiple backend services.

Common responsibilities:

* Routing

* Authentication

* Rate limiting

* Logging

* Load balancing integration

74\. What is Eureka Server?

A service registry used by microservices to register and discover other services.

75\. What is service discovery?

The process of dynamically locating service instances without hardcoding their IP addresses.

76\. What is OpenFeign?

A declarative HTTP client that simplifies communication between microservices.

```java
@FeignClient(name = "product-service")
interface ProductClient {

    @GetMapping("/products/{id}")
    Product getProduct(
        @PathVariable Long id
    );
}
```

77\. What is load balancing?

Distributing requests across multiple service instances.

Spring Cloud LoadBalancer provides client-side load balancing support.

78\. What is Circuit Breaker?

A pattern that temporarily stops calls to an unhealthy service to prevent cascading failures.

Resilience4j is commonly used for this.

79\. What is Config Server?

Spring Cloud Config Server provides centralized external configuration for distributed applications.

80\. How do microservices communicate?

Common approaches:

* REST APIs

* OpenFeign

* gRPC

* Kafka

* RabbitMQ

* WebSocket

81\. What is Kafka?

Apache Kafka is a distributed event-streaming platform used for asynchronous communication and event processing.

82\. Difference between Kafka and RabbitMQ?

| Kafka                                    | RabbitMQ                           |
| ---------------------------------------- | ---------------------------------- |
| Distributed event streaming              | Message broker                     |
| Partitioned event logs                   | Queues and exchanges               |
| Event replay supported through retention | Message acknowledgment and routing |
| High-throughput streaming                | Flexible message routing           |

### 9\. Spring Boot Actuator and Testing

83\. What is Spring Boot Actuator?

Provides production-ready endpoints for monitoring and managing applications.

Common endpoints:

| Endpoint          | Purpose                 |
| ----------------- | ----------------------- |
| /actuator/health  | Application health      |
| /actuator/info    | Application information |
| /actuator/metrics | Application metrics     |
| /actuator/env     | Environment properties  |
| /actuator/beans   | Spring beans            |

Sensitive endpoints should not be publicly exposed without appropriate security.

84\. What is JUnit?

A Java testing framework used to write and execute unit tests.

85\. What is Mockito?

A framework used to create mock objects for unit testing.

86\. Difference between unit and integration testing?

| Unit Testing                | Integration Testing                   |
| --------------------------- | ------------------------------------- |
| Tests individual components | Tests interactions between components |
| Dependencies often mocked   | Uses real or test infrastructure      |
| Faster                      | Generally slower                      |

87\. What is @SpringBootTest?

Loads the Spring application context for integration testing.

88\. What is @WebMvcTest?

Loads a limited Spring MVC test context, typically for testing controllers.

89\. What is MockMvc?

Allows testing Spring MVC request handling without starting a real HTTP server.

90\. What is Testcontainers?

A library that runs disposable containers for integration testing, such as PostgreSQL, Redis and Kafka.

### 10\. Scenario-Based Spring Boot Interview Questions

These are particularly important because interviewers often ask how you would solve practical backend problems.

| No. | Interview question                                         | Expected answer                                          |
| --- | ---------------------------------------------------------- | -------------------------------------------------------- |
| 91  | How do you handle exceptions across all APIs?              | @RestControllerAdvice                                    |
| 92  | How do you validate incoming request data?                 | @Valid and Bean Validation                               |
| 93  | How do you prevent duplicate user registration?            | Unique database constraint and proper exception handling |
| 94  | How do you secure REST APIs?                               | Spring Security, authentication and authorization        |
| 95  | How do you improve API performance?                        | Caching, pagination, indexing and query optimization     |
| 96  | How do you handle multiple database operations atomically? | @Transactional                                           |
| 97  | How do you communicate between microservices?              | REST, Feign, Kafka or gRPC                               |
| 98  | How do you handle service failure?                         | Timeouts, retries, circuit breakers and fallbacks        |
| 99  | How do you manage different environments?                  | Profiles and external configuration                      |
| 100 | How do you monitor Spring Boot applications?               | Actuator, metrics and centralized logging                |

### 11\. Practical Spring Boot Coding Interview Questions

These are projects and coding tasks worth practising.

| No. | Practical task                                      |
| --- | --------------------------------------------------- |
| 1   | Create CRUD REST APIs for Employee                  |
| 2   | Connect Spring Boot with PostgreSQL                 |
| 3   | Implement DTO pattern                               |
| 4   | Implement global exception handling                 |
| 5   | Implement request validation                        |
| 6   | Implement pagination and sorting                    |
| 7   | Create one-to-many entity relationships             |
| 8   | Implement JWT authentication                        |
| 9   | Implement role-based authorization                  |
| 10  | Implement file upload and download                  |
| 11  | Implement search using JPA queries                  |
| 12  | Implement database transactions                     |
| 13  | Create a custom repository query                    |
| 14  | Implement caching with Redis                        |
| 15  | Implement communication between two microservices   |
| 16  | Implement Kafka producer and consumer               |
| 17  | Write unit tests using Mockito                      |
| 18  | Dockerize Spring Boot with PostgreSQL               |
| 19  | Implement API rate limiting                         |
| 20  | Implement centralized logging and health monitoring |

### 12\. Important Spring Boot Architecture

Understand this flow because interviewers frequently ask you to explain how a request travels through a Spring Boot application.

![Spring Boot Interview Questions (2026) | 60+ Questions With Answers and Code](https://images.openai.com/static-rsc-4/v5AIqtJRLx8EXZmdwvGGb4KaSGACygg-B8QI4JYY4txDGSAslX0Pov3oKI1JJILEL--x9wQY7ZD8go3x_lZ_6MmnNnzmi_BR7pfo8AR1x-xWnSTFlolkTqpAspz4AnXHFENkOZORs6twce3I-8Th6Co4d2bWwZEKLR5aOuy61JCRAKnAvf5ffc-_9UTR49rI?purpose=fullsize)

Example project structure:

```text
src/main/java/com/example/app
│
├── controller
│   └── UserController.java
│
├── service
│   └── UserService.java
│
├── repository
│   └── UserRepository.java
│
├── entity
│   └── User.java
│
├── dto
│   └── UserRequest.java
│
├── exception
│   └── GlobalExceptionHandler.java
│
└── Application.java
```

Explain request flow:

* Client sends HTTP request.

* Controller receives request.

* Controller calls service.

* Service executes business logic.

* Repository communicates with database.

* Database returns data.

* Service returns result.

* Controller sends HTTP response.

### 13\. Your Spring Boot Interview Preparation Plan

For entry-level Java backend interviews, I recommend this study order.

### 14-day preparation roadmap

Preparation progress

0/9 topics

Day 1–2 — Spring fundamentals, IoC, DI and Beans

Day 3–4 — REST API, HTTP methods, status codes and DTO

Day 5–6 — JPA, Hibernate, relationships and SQL

Day 7 — Validation and global exception handling

Day 8–9 — Spring Security, JWT and BCrypt

Day 10 — Transactions and ACID

Day 11–12 — Microservices, Feign, Gateway and Kafka

Day 13 — JUnit, Mockito, Actuator and Docker

Day 14 — Mock interview and project explanation

