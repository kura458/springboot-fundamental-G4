# Spring Boot Fundamentals – Group 4

A group learning resource covering the fundamentals of building a Java REST API with Spring Boot and Maven. The guide walks through project generation, common annotations, dependency management, a basic controller, and running the application locally.

## What this guide covers

1. Introduction to Spring Boot and its conventions
2. Creating a Maven project with Spring Initializr or the VS Code Spring extension
3. Understanding a typical Spring Boot project structure
4. Common Spring annotations
5. Managing dependencies with Maven
6. Creating a simple `GET /hello` REST endpoint
7. Running and testing the application locally

## Example technology choices

The walkthrough uses the following example setup:

- Java 17
- Maven
- Spring Boot
- Spring Web
- Spring Data JPA (when persistence is needed)
- H2 or MySQL as example database options
- Visual Studio Code

These are tutorial examples, not a guarantee that every dependency is configured in a runnable application in this repository. Check the generated project's `pom.xml` and Java version before running it.

## Create a practice project

1. Open [Spring Initializr](https://start.spring.io/).
2. Choose Maven and Java.
3. Select a Spring Boot version compatible with your installed JDK.
4. Add **Spring Web** for the REST API example.
5. Generate and extract the project.
6. Open the project root in VS Code or IntelliJ IDEA.

Add database dependencies such as Spring Data JPA and a database driver only when the project requires persistence.

## Example REST controller

Create a controller such as `HelloController.java`:

```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Spring Boot!";
    }
}
```

Make sure the controller package is inside the package scanned by the main `@SpringBootApplication` class.

## Run a generated Maven project

On Windows, open a terminal in the project root and use the Maven Wrapper if it exists:

```cmd
mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

If the application starts on port 8080, test the example endpoint:

```text
http://localhost:8080/hello
```

Expected response for the sample controller:

```text
Hello, Spring Boot!
```

## Common annotations

| Annotation | Typical purpose |
|---|---|
| `@SpringBootApplication` | Application entry point and auto-configuration |
| `@RestController` | REST controller with response bodies |
| `@RequestMapping` | Maps a base request path |
| `@GetMapping`, `@PostMapping` | Maps HTTP request methods |
| `@Service` | Marks a service-layer component |
| `@Repository` | Marks a persistence component |
| `@Entity` | Maps a class to a database entity |
| `@Id` | Identifies an entity's primary key |
| `@Bean` | Declares an object managed by Spring |

## References

- [Spring Boot documentation](https://docs.spring.io/spring-boot/index.html)
- [Spring Initializr](https://start.spring.io/)
- [Maven documentation](https://maven.apache.org/guides/)
- [Spring Guides](https://spring.io/guides)

---

**Group:** 4  
**Purpose:** Educational reference for learning Spring Boot fundamentals.
