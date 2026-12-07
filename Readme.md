**GitHub repository URL** [Mashrafi24/Spring-Boot-assessment](https://github.com/Mashrafi24/Spring-Boot-assessment)

# Spring Boot Cognitive Skills Assessment

Each answer identifies the problem, explains its effect, and shows the corrected Java code. The examples use Java 17 and the Jakarta imports from the `springbasic` tutorial. Each public class or interface goes in its own file.

## Assessment overview

| Question | What goes wrong | Main fix |
| --- | --- | --- |
| [Q1. Main class](#q1-framework-basics-and-the-main-class) | Missing import and Boot configuration | Import `SpringApplication`, add `@SpringBootApplication`, and forward `args` |
| [Q2. Stereotypes](#q2-stereotype-annotations) | Spring cannot inject the repository | Register it with `@Repository` and mark the service with `@Service` |
| [Q3. Initialization](#q3-dependency-injection-and-initialization-order) | The constructor reads a field that is still `null` | Use constructor injection or `@PostConstruct` |
| [Q4. Bean selection](#q4-ambiguous-dependency) | Two beans match one dependency | Choose a default with `@Primary` or select one with `@Qualifier` |
| [Q5. IoC](#q5-ioc-and-bean-configuration) | The service creates its own connection pool | Inject the managed `DataSource` |
| [Q6. JPA entity](#q6-jpa-entity-mapping) | The entity has a syntax error and no primary key | Add the semicolon and declare the ID mapping |
| [Q7. JPA repository](#q7-spring-data-jpa-repository) | The declaration and query signature are incomplete | Use a typed repository interface and supply both query arguments |
| [Q8. JDBC](#q8-jdbc-security-and-resource-management) | SQL accepts raw input and resources stay open | Bind the parameter and close resources automatically |
| [Q9. REST controller](#q9-rest-controller-and-request-binding) | The request values and response body are not bound correctly | Use `@RestController`, `@PathVariable`, and `@RequestBody` |
| [Q10. HTTP responses](#q10-http-semantics-and-error-handling) | A missing product can return `500` and deletion uses `POST` | Return `404` for a missing product and use `DELETE` with `204` on success |

## Q1. Framework basics and the main class

**Problem.** The `SpringApplication` import and `@SpringBootApplication` annotation are missing. The call also leaves out the `args` from `main`.

**Why it fails.** The missing import prevents compilation. The annotation enables Boot's usual configuration and component scanning under `com.example.demo`. The one-argument call is valid because `run` accepts a variable number of arguments. Forwarding `args` lets Boot receive options such as `--server.port=9090`. [SpringApplication API](https://docs.spring.io/spring-boot/3.5/api/java/org/springframework/boot/SpringApplication.html)

**Corrected code**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Q2. Stereotype annotations

**Problem.** `OrderService` uses a persistence stereotype, and the concrete `OrderRepository` has no bean registration.

**Why it fails.** Spring can discover `OrderService` through `@Repository`. Startup fails when it cannot find an `OrderRepository` bean to inject. Register the repository in a scanned package and pass it to the service constructor. A `@Bean` method is another way to register it.

**Corrected code**

`OrderService.java`

```java
import java.util.List;
import org.springframework.stereotype.Service;

@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

`OrderRepository.java`

```java
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

## Q3. Dependency injection and initialization order

**Problem.** The constructor calls `gateway.init()` on a field that Spring injects later.

**Why it fails.** The field is still `null` when the constructor runs, so `init()` throws a `NullPointerException`. Both fixes need a registered `PaymentGateway` bean.

```mermaid
flowchart LR
    A["Constructor runs"] --> B["Spring injects the gateway field"]
    B --> C["Spring calls the @PostConstruct method"]
```

**Fix 1. Pass the gateway into the constructor.** The constructor can call `init()` as soon as it has the gateway.

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2. Move `init()` into a `@PostConstruct` method.** Spring calls this method after setting the field.

```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    void initializeGateway() {
        gateway.init();
    }
}
```

## Q4. Ambiguous dependency

**Problem.** `AlertService` asks for one `Notifier`. Both `EmailNotifier` and `SmsNotifier` match.

**Why it fails.** Spring has no rule for choosing a bean, so startup fails with `NoUniqueBeanDefinitionException`, usually wrapped in `UnsatisfiedDependencyException`.

**Fix 1. Pick a default.** Add `@Primary` from `org.springframework.context.annotation` to `EmailNotifier`. Spring will use it when an injection point asks for a `Notifier` without naming one.

```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {
    @Override
    public void send(String msg) {
        // Keep the existing email implementation.
    }
}
```

**Fix 2. Pick a bean for this constructor.** Use `@Qualifier` from `org.springframework.beans.factory.annotation` to ask for the bean named `emailNotifier`.

```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

## Q5. IoC and bean configuration

**Problem.** `ReportService` calls `new AppConfig().dataSource()` each time `run()` executes.

**Why it fails.** The service calls the factory method on an object it created itself. Each call creates another connection pool outside Spring's lifecycle. Keep the `@Bean` method and inject the managed `DataSource` through the service constructor.

**Corrected code**

```java
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {
    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use the injected dataSource for the report.
    }
}
```

## Q6. JPA entity mapping

**Problems and fixes**

1. Add a semicolon after `private String email` so the class compiles.
2. Put `@Id` on `id`. JPA needs a primary key to tell one student row from another.
3. If the database should generate IDs, add `@GeneratedValue`. This example uses `IDENTITY`, which requires an identity column. If the app assigns IDs itself, it has to set one before saving a new student.
4. Add getters and setters so the rest of the app can read and update the student. With `@Id` on the field, JPA can access the fields directly. The original public constructor with no arguments is valid. The protected one below works too. [Jakarta Persistence specification](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1.html)

**Corrected code**

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    protected Student() {
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

## Q7. Spring Data JPA repository

**Problem.** The repository is declared as a class, `JpaRepository` is missing the ID type, and the query declares only one argument.

**Why it fails.** Spring Data creates the implementation of the repository interface. It needs the entity type and ID type. It also reads `findByNameAndAge` as two conditions, so the method needs both arguments and the entity needs both properties. Add `private int age;` to the `Student` class from Q6 to use the example below. [Spring Data JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)

**Corrected code**

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

## Q8. JDBC security and resource management

**Problems.** The method puts `city` directly into its SQL string and leaves the connection, statement, and result set open.

**Why it fails.** Input can change the SQL query, and repeated calls can exhaust database resources. A `PreparedStatement` passes `city` as a value. Try-with-resources closes the JDBC objects even if the query fails.

**Corrected code with plain JDBC**

The method uses the same `url`, `user`, and `pass` fields.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {
        stmt.setString(1, city);
        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

**Alternative with `JdbcTemplate`**

If the class already has an injected `JdbcTemplate`, it can bind `city` and manage the JDBC resources.

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

## Q9. REST controller and request binding

**Problem.** The controller uses `@Controller` by itself and leaves off `@PathVariable` and `@RequestBody`.

**Why it fails.** Spring needs `@PathVariable("id")` to bind `5` from `GET /api/users/5` and `@RequestBody` to deserialize the JSON sent to `POST /api/users`. `@RestController` tells Spring to write the returned value to the response body. The corrected POST also returns `201 Created` when the user is saved. [Spring MVC request mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)

**Corrected code**

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable("id") Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User saved = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
```

## Q10. HTTP semantics and error handling

**Problems and fixes**

1. **Optional handling.** Calling `.get()` on an empty `Optional` throws `NoSuchElementException`, which can produce a `500 Internal Server Error`. Use `orElseThrow()` with a `ResponseStatusException` so a missing product returns `404 Not Found`.
2. **HTTP method and URI.** Change `POST /api/products/delete/{id}` to `DELETE /api/products/{id}`. The URI identifies the product, and the HTTP method describes the action.
3. **Response status.** The original handler replies with `200 OK` and the text `deleted`. The corrected endpoint returns `204 No Content` with an empty body after a successful deletion. It returns `404 Not Found` if the product is missing.

```mermaid
flowchart TD
    A["Request for /api/products/{id}"] --> B{"Does the product exist?"}
    B -->|No| C["404 Not Found"]
    B -->|Yes| D{"Which HTTP method?"}
    D -->|GET| E["200 OK with the product"]
    D -->|DELETE| F["Delete the product and return 204 No Content"]
```

**Corrected code**

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable("id") Long id) {
        return requireProduct(id);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable("id") Long id) {
        Product product = requireProduct(id);
        repo.delete(product);
        return ResponseEntity.noContent().build();
    }

    private Product requireProduct(Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product " + id + " was not found"));
    }
}
```

## Tutorial reference

Ziaur Rahman, *Spring Framework and Spring Boot* (`springbasic.pdf`), Chapters 1–7 and Appendix A.
