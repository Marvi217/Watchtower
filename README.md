# Watchtower — URL Monitoring System

A distributed system for monitoring website availability and response times. Built with Spring Boot, PostgreSQL, and Docker.

## 🎯 Project Overview

Watchtower allows you to:
- Add URLs to monitor
- Automatically ping them at regular intervals
- Track response times and availability history
- Get notified when sites go down
- View detailed metrics and statistics

## 🏗️ Architecture

The system is built as a set of microservices:

```
┌─────────────────────────────────────────────────────────────┐
│                     API Service (Port 8080)                  │
│  - REST API for CRUD operations                              │
│  - URL check management                                       │
│  - Metrics aggregation                                        │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ├─→ PostgreSQL Database
                       │
┌─────────────────────────────────────────────────────────────┐
│              Pinger Service (Coming Soon)                     │
│  - Scheduled URL pinging                                      │
│  - Response time measurement                                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│           Notification Service (Coming Soon)                  │
│  - Alert notifications                                        │
│  - Downtime reporting                                         │
└─────────────────────────────────────────────────────────────┘
```

## 🛠️ Tech Stack

### Backend
- **Java 21** — Modern language features
- **Spring Boot 3.3+** — Framework for building REST APIs
- **Spring Data JPA** — ORM for database operations
- **Hibernate 7** — JPA implementation
- **PostgreSQL 16** — Relational database

### DevOps & Testing
- **Docker** — Containerization
- **Docker Compose** — Local environment orchestration
- **JUnit 5** — Unit testing
- **Testcontainers** — Integration testing with real PostgreSQL
- **Gradle 8** — Build automation

### Code Quality
- **Lombok** — Reduce boilerplate code
- **Spring Boot DevTools** — Development convenience

## 📋 Prerequisites

Before you start, make sure you have installed:

- **Java 21+** — [Download](https://www.oracle.com/java/technologies/downloads/#java21)
- **Docker Desktop** — [Download](https://www.docker.com/products/docker-desktop)
- **Git** — [Download](https://git-scm.com/)
- **IDE** — IntelliJ IDEA, VS Code, or Eclipse

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Marvi217/Watchtower.git
cd Watchtower
```

### 2. Local Development (Without Docker)

Start PostgreSQL first:

```bash
docker-compose up postgres
```

In another terminal, start the API service:

```bash
cd api-service
./gradlew bootRun
```

The API will be available at `http://localhost:8080`

### 3. Local Development (With Docker)

Build and start all services:

```bash
docker-compose up --build
```

Or if you prefer to run in the background:

```bash
docker-compose up --build -d
```

View logs:

```bash
docker-compose logs -f api-service
```

Stop services:

```bash
docker-compose down
```

## 🧪 Testing

### Run All Tests

```bash
cd api-service
./gradlew test
```

### Run Tests with Coverage

```bash
./gradlew test jacocoTestReport
```

### Integration Tests

Tests use **Testcontainers** to spin up a real PostgreSQL instance:

```bash
./gradlew test --tests "*IT"
```

## 📡 API Endpoints

### Health Check

```bash
GET /api/health
```

Response:
```json
{
  "status": "Watchtower API is running"
}
```

### Create URL Check (Coming Soon)

```bash
POST /api/checks
Content-Type: application/json

{
  "url": "https://example.com",
  "name": "Example Website",
  "intervalSeconds": 300
}
```

### Get All Checks (Coming Soon)

```bash
GET /api/checks
```

### Get Check History (Coming Soon)

```bash
GET /api/checks/{id}/history
```

## 📁 Project Structure

```
Watchtower/
├── api-service/                    # REST API Service
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/pl/watchtower/apiservice/
│   │   │   │   ├── controller/     # REST endpoints
│   │   │   │   ├── service/        # Business logic
│   │   │   │   ├── repository/     # Data access
│   │   │   │   ├── entity/         # JPA entities
│   │   │   │   ├── dto/            # Data transfer objects
│   │   │   │   └── exception/      # Custom exceptions
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   │       └── java/pl/watchtower/apiservice/
│   │           ├── controller/     # Controller tests
│   │           ├── service/        # Service tests
│   │           └── integration/    # Integration tests
│   ├── build.gradle
│   ├── settings.gradle
│   └── Dockerfile
│
├── docker-compose.yml              # Local environment setup
├── README.md                        # This file
└── .gitignore
```

## 🔄 Development Workflow

### Before Starting

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes in the `api-service` directory

3. Write tests for new functionality

4. Run tests locally:
   ```bash
   ./gradlew test
   ```

### Committing Code

Follow conventional commits:

```bash
git commit -m "feat: add URL check creation endpoint"
git commit -m "fix: resolve NPE in URL validation"
git commit -m "test: add integration tests for health check"
git commit -m "refactor: simplify URL validation logic"
```

### Push to GitHub

```bash
git push origin feature/your-feature-name
```

Then open a Pull Request.

## 🎯 Next Steps (Roadmap)

- [x] Initial Spring Boot project setup
- [x] PostgreSQL integration with Docker
- [x] Basic project structure
- [ ] **Phase 1** — URL Check CRUD endpoints
- [ ] **Phase 1** — PostgreSQL persistence with Hibernate
- [ ] **Phase 1** — Request validation and error handling
- [ ] **Phase 1** — Integration tests with TestContainers
- [ ] **Phase 2** — Extract Pinger service (microservice #2)
- [ ] **Phase 2** — Service-to-service communication (REST/events)
- [ ] **Phase 3** — Notification service (microservice #3)
- [ ] **Phase 3** — GitHub Actions CI/CD pipeline
- [ ] **Phase 4** — Kotlin implementation (pinger service)
- [ ] **Phase 4** — Quarkus alternative (performance testing)
- [ ] **Phase 4** — AWS ECS deployment with Terraform

## 📚 Learning Resources

Used in this project:

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA Guide](https://spring.io/projects/spring-data-jpa)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Testcontainers Guide](https://testcontainers.com/)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)

## 🤝 Contributing

This is a personal learning project for the Atipera junior developer recruitment process. However, contributions and suggestions are welcome!

## 📝 Architecture Decisions

### Why PostgreSQL over H2?

H2 is an in-memory database great for development but doesn't mirror production. PostgreSQL is used in Atipera's stack and provides:
- Real persistence
- Better performance testing
- Closer match to production environment

### Why Docker Compose for local development?

Docker Compose ensures the development environment matches production as closely as possible:
- Same database version
- Same networking
- Easy multi-service orchestration later

### Why JPA/Hibernate?

JPA provides:
- ORM abstraction
- Type-safe queries (Criteria API)
- Batch operations
- Caching support
- Easy migration to reactive with Spring Data R2DBC later

## 🐛 Troubleshooting

### PostgreSQL connection refused

Make sure PostgreSQL container is running:

```bash
docker-compose ps
```

If not running:

```bash
docker-compose up postgres
```

### Port already in use

If port 8080 or 5432 is already in use, modify `docker-compose.yml`:

```yaml
ports:
  - "8081:8080"  # Change first number to available port
```

### Gradle build fails

Clean and rebuild:

```bash
./gradlew clean build
```

If issues persist, delete `.gradle` folder and try again:

```bash
rm -rf .gradle
./gradlew build
```

## 📧 Contact

- GitHub: [@Marvi217](https://github.com/Marvi217)
- Email: t.niedziolka3@gmail.com

## 📄 License

This project is open source and available under the MIT License.

---

**Last Updated:** May 2026  
**Status:** Active Development
