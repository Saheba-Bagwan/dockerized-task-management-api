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
```

## Configuration

Copy the example environment file and configure your database credentials:

```bash
cp .env.example .env
```

The `.env` file is excluded from Git.

## Docker Deployment

Create the external network and persistent volume:

```bash
docker network create task-network
docker volume create task-postgres-data
```

Build and start the application:

```bash
docker compose up -d --build
```

Check containers and logs:

```bash
docker compose ps
docker compose logs -f api
```

## API Endpoints

Base URL: `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Retrieve all tasks |
| GET | /api/tasks/{id} | Retrieve a task |
| PUT | /api/tasks/{id} | Update a task |
| DELETE | /api/tasks/{id} | Delete a task |

## Health Check

`http://localhost:8080/actuator/health`

## Docker Image Optimisation

The runtime was changed from the standard Java 21 JRE image to Java 21 JRE Alpine.

| Version | Image disk usage |
|---|---:|
| 2.0 | 565 MB |
| 3.0 | 403 MB |

**Reduction: 162 MB (approximately 28.7%).**

The final container runs as the non-root user `appuser`.

## Database Persistence

PostgreSQL data is stored in the named Docker volume `task-postgres-data` and persists across container restarts.

## Stop the Application

```bash
docker compose down
```

This stops the containers without deleting the persistent database volume.

## Technologies

- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL 16
- Maven
- Docker and Docker Compose
- Spring Boot Actuator
- Linux
