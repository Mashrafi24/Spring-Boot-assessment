GitHub repository URL: (https://github.com/Mashrafi24/Spring-Boot-assessment)

# Spring Boot Cognitive Skills Assessment

These are separate Java 17 examples based on the `springbasic` tutorial. They use Jakarta imports and build on the domain classes from the questions. Each public class or interface goes in its own file.

## Q1. Framework basics and the main class

The code first fails to compile because it is missing the `SpringApplication` import. Once that is fixed, the main class still needs `@SpringBootApplication`. That annotation tells Boot to apply its usual configuration and look for components in `com.example.demo` and its subpackages.

The call to `run(DemoApplication.class)` accepts zero command-line arguments. I would pass `args` so an option like `--server.port=9090` actually reaches Spring Boot. [SpringApplication API](https://docs.spring.io/spring-boot/3.5/api/java/org/springframework/boot/SpringApplication.html)
The call to `run(DemoApplication.class)` is valid because the varargs parameter accepts zero arguments. Passing `args` forwards options such as `--server.port=9090` to Spring Boot. [SpringApplication API](https://docs.spring.io/spring-boot/3.5/api/java/org/springframework/boot/SpringApplication.html)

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

Spring can find `OrderService` because it carries `@Repository`, but `@Service` better describes its job. Startup fails because Spring has no `OrderRepository` bean to inject.

I would put `@Repository` on `OrderRepository` and keep it in a package that Spring scans. A `@Bean` method would also register it. Then `OrderService` can take the repository through its constructor.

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

When the constructor calls `gateway.init()`, Spring has yet to set the `gateway` field. The field is still `null`, so the call throws a `NullPointerException`. Both fixes need a registered `PaymentGateway` bean.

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

`AlertService` asks for one `Notifier`, but Spring finds two beans that fit. Since it has no rule for choosing between `EmailNotifier` and `SmsNotifier`, startup fails with `NoUniqueBeanDefinitionException`, usually wrapped in `UnsatisfiedDependencyException`.

**Fix 1. Pick a default.** Add `@Primary` from `org.springframework.context.annotation` to `EmailNotifier`. Spring will use it when an injection point asks for a `Notifier` without naming one.

**Fix 2. Pick a bean for this constructor.** Use `@Qualifier` from `org.springframework.beans.factory.annotation` to ask for the bean named `emailNotifier`.

```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

## Q5. IoC and bean configuration

`ReportService` calls `new AppConfig().dataSource()` each time `run()` executes. That calls the factory method on an object the service created itself, so every call builds another connection pool. Spring can only share and close the pool it manages. Keep the `@Bean` method and let Spring pass that `DataSource` into the service's constructor.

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

1. Add a semicolon after `private String email` so the class compiles.
2. Put `@Id` on `id`. JPA needs a primary key to tell one student row from another.
3. If the database should generate IDs, add `@GeneratedValue`. This example uses `IDENTITY`, which requires an identity column. If the app assigns IDs itself, it has to set one before saving a new student.
4. Add getters and setters so the rest of the app can read and update the student. With `@Id` on the field, JPA can access the fields directly. The original public constructor with no arguments is valid. The protected one below works too. [Jakarta Persistence specification](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1.html)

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

Make `StudentRepository` an interface so Spring Data can implement it. `JpaRepository<Student, Long>` tells Spring Data which entity it handles and what type its ID is. Repository scanning can find the interface without `@Repository`.

Spring Data reads `findByNameAndAge` as two conditions, so the method needs both arguments. The `Student` class from Q6 also needs an `age` field, such as `private int age;`. If the model only needs names, `findByName(String name)` is enough. [Spring Data JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

## Q8. JDBC security and resource management

The first problem is SQL injection. The method pastes `city` straight into the SQL, so input can change the query. A `PreparedStatement` keeps the SQL fixed and passes `city` separately as a value.

The second problem is that the method never closes the connection, statement, or result set. Try-with-resources closes all three, even if the query fails. The code below uses the same `url`, `user`, and `pass` fields.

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

If the class already has an injected `JdbcTemplate`, the same query can be written as follows. `JdbcTemplate` binds `city` as a parameter and manages the JDBC resources.

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

## Q9. REST controller and request binding

For `GET /api/users/5`, `@PathVariable("id")` tells Spring to take `5` from the URL and use it as `id`. For `POST /api/users`, `@RequestBody` tells Spring to read the JSON body into a `User`.

Use `@RestController` so Spring writes the returned object to the response body. The example receives `UserService` through the constructor and sends `201 Created` when the user is saved. [Spring MVC request mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)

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

1. If the product is missing, `.get()` on the empty `Optional` throws `NoSuchElementException` and can turn a missing product into a `500` response. Return `404 Not Found` for that case.
2. Use `DELETE /api/products/{id}`. The URL says which product to use and `DELETE` says what to do with it.
3. The original delete method sends `200 OK` with the text `deleted`. The revised endpoint sends `204 No Content` with an empty body after a successful deletion. It returns `404` if there was no product to delete.
1. **Optional handling.** Calling `.get()` on an empty `Optional` throws `NoSuchElementException`, which can produce a `500 Internal Server Error`. Use `orElseThrow()` with a `ResponseStatusException` so a missing product returns `404 Not Found`.
2. **HTTP method and URI.** Change `POST /api/products/delete/{id}` to `DELETE /api/products/{id}`. The URI identifies the product, and the HTTP method describes the action.
3. **Response status.** The original handler replies with `200 OK` and the text `deleted`. The corrected endpoint returns `204 No Content` with an empty body after a successful deletion. It returns `404 Not Found` if the product is missing.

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
        return repo.findById(id).orElseThrow(() ->
            new ResponseStatusException(HttpStatus.NOT_FOUND, "Product " + id + " was not found"));
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product " + id + " was not found"));
    }
}
```

## Tutorial reference

Ziaur Rahman, *Spring Framework and Spring Boot* (`springbasic.pdf`), Chapters 1–7 and Appendix A.
