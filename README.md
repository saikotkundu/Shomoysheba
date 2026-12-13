# Shomoysheba

A Spring Boot REST API application for management purpose secured with JWT-based authentication and role-based authorization. The project demonstrates a clean layered architecture (API -> Service -> Repository) with request logging via AOP and secure password handling using BCrypt.

## Table of Contents
- Overview
- Tech Stack
- Project Structure
- Getting Started
- Configuration
- Build & Run
- API Endpoints
- Development Notes
- Testing
- License

## Overview
Core features:
- User registration and login
- JWT issuance and validation (stateless auth)
- Role-based access control (ADMIN and USER)
- Profile retrieval and update
- Change and reset password flows
- Centralized security (Spring Security)
- Request logging via Spring AOP
- MySQL-backed persistence using Spring JDBC (JdbcTemplate)

## Tech Stack
- Language: Java 17
- Runtime: Spring Boot 3.5.3
- Build: Maven (wrapper included: mvnw/mvnw.cmd)
- Web: spring-boot-starter-web (embedded Tomcat)
- Security: spring-boot-starter-security, BCrypt password encoder
- Auth: JSON Web Tokens (jjwt-api, jjwt-impl, jjwt-jackson)
- Persistence: Spring JDBC (JdbcTemplate), MySQL Connector/J
- Validation: Jakarta Bean Validation (hibernate-validator)
- AOP/Logging: spring-boot-starter-aop
- Mail: spring-boot-starter-mail (prepared for email flows)
- JSON: Jackson (jackson-databind)
- Testing: spring-boot-starter-test (JUnit, AssertJ, etc.)

## Project Structure
```
Shomoysheba/
├─ pom.xml
├─ mvnw
├─ mvnw.cmd
├─ .mvn/
│  └─ wrapper/
│     └─ maven-wrapper.properties
├─ src/
│  ├─ main/
│  │  ├─ java/
│  │  │  └─ com/example/project/
│  │  │     ├─ ProjectApplication.java
│  │  │     ├─ api/
│  │  │     │  └─ UserAPI.java
│  │  │     ├─ aspect/
│  │  │     │  └─ LoggingAspect.java
│  │  │     ├─ config/
│  │  │     │  └─ SecurityConfig.java
│  │  │     ├─ entity/
│  │  │     │  └─ User.java
│  │  │     ├─ jwt/
│  │  │     │  ├─ AuthEntryPoint.java
│  │  │     │  ├─ AuthFilter.java
│  │  │     │  └─ JwtUtil.java
│  │  │     ├─ repository/
│  │  │     │  └─ UserRepository.java
│  │  │     └─ service/
│  │  │        ├─ CustomUserService.java
│  │  │        ├─ EmailService.java
│  │  │        └─ UserService.java
│  │  └─ resources/
│  │     ├─ jsonFormat.txt
│  │     └─ schema.sql
│  └─ test/
│     └─ java/
│        └─ com/example/project/
│           └─ ProjectApplicationTests.java
├─ .gitignore
├─ .gitattributes
├─ LICENSE
└─ README.md
```

Layered architecture:
- API layer (controllers): HTTP endpoints and request/response mapping.
- Service layer: business logic and orchestration.
- Repository layer: database access via JdbcTemplate.
- Config/Security: HTTP security, CORS, filters, password encoder.
- JWT: token generation, validation, claims parsing.
- AOP: cross-cutting logging concerns.

## Getting Started
Prerequisites:
- Java 17+
- MySQL 8+
- Maven (optional; Maven Wrapper provided)

Clone and open the project, then create a MySQL database (or use an existing one):
```
CREATE DATABASE shomoysheba;
```

## Configuration
Create an application.properties file at src/main/resources (if it doesn’t exist) and configure the datasource. Replace placeholders with your local values.

Example src/main/resources/application.properties:
```
spring.datasource.url=jdbc:mysql://localhost:3306/shomoysheba?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username={{DB_USERNAME}}
spring.datasource.password={{DB_PASSWORD}}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Initialize schema.sql on startup
spring.sql.init.mode=always
spring.sql.init.schema-locations=classpath:schema.sql

# Server port (optional)
# server.port=8080

# Logging (optional)
# logging.level.org.springframework.security=INFO
# logging.level.com.example.project=DEBUG
```

Notes:
- schema.sql creates the users table on startup when spring.sql.init.mode=always is set.
- Passwords are stored hashed with BCrypt.
- CORS is permissive for development (all origins). Tighten this for production.
- JWT secret is currently hard-coded in JwtUtil. For production, refactor JwtUtil to read a secret from configuration (e.g., jwt.secret) or environment variables.

## Build & Run
Using Maven Wrapper (recommended):

Windows PowerShell / CMD:
```
./mvnw.cmd spring-boot:run
```

macOS/Linux:
```
./mvnw spring-boot:run
```

Package a runnable JAR:
```
./mvnw clean package
java -jar target/project-0.0.1-SNAPSHOT.jar
```

## API Endpoints
Base path: /api/users

Public:
- POST /register — Register a new user
- POST /login — Authenticate and receive a JWT (Bearer token)
- POST /forgot-password — Initiate password reset

Authenticated (Bearer token required in Authorization header):
- POST /profile — Get current user profile
- PUT /update — Update name and email of current user
- POST /change-password — Change password (requires oldPassword and newPassword)

Role-based (ADMIN):
- GET /all — List all users

Headers:
- Authorization: Bearer {{JWT_TOKEN}}

## Development Notes
- Security:
  - Passwords are BCrypt-encoded.
  - Stateless sessions with JWT + OncePerRequestFilter.
  - AuthEntryPoint handles unauthorized responses.
- Persistence:
  - JdbcTemplate-based repository; no JPA/Hibernate entities are persisted automatically.
  - Ensure the MySQL datasource is configured before running.
- AOP:
  - LoggingAspect can log method calls/executions (adjust as needed).
- CORS:
  - Currently allows all origins for development convenience.

## Testing
Run tests:
```
./mvnw test
```

## License
This project is licensed. See the LICENSE file for details.
