# Spring Boot Blog API

Simple RESTful Blog API built with Spring Boot, Spring Data JPA and H2.

## Features
- CRUD for Users, Posts and Comments
- Relationships:
  - User (1) → Post (N)
  - Post (1) → Comment (N)
- DTOs and basic validation
- H2 in-memory database
- OpenAPI docs via springdoc

## Running

```bash
mvn spring-boot:run
```

Then open:

- API docs: `http://localhost:8080/swagger-ui.html`
- H2 console: `http://localhost:8080/h2-console`  (JDBC URL: `jdbc:h2:mem:testdb`)
```
