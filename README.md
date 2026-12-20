# Task Management API

A containerised REST API built with Java 21, Spring Boot, PostgreSQL and Docker Compose.

## Architecture

- Spring Boot REST API
- PostgreSQL 16 database
- Docker multi-stage build
- Docker Compose orchestration
- Persistent PostgreSQL volume
- Dedicated Docker network
- Container health checks
- Environment-based configuration
- Non-root application container

## Requirements

- Docker Engine
- Docker Compose
- Git

Java and Maven are not required locally because the application is built inside Docker.

## Project Structure

```text
task-management-api/
├── src/
│   └── main/
│       ├── java/com/saheba/taskmanagement/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── entity/
│       │   └── repository/
│       └── resources/
│           └── application.properties
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── mvnw
└── pom.xml
