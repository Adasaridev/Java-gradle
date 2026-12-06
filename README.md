# Product Microservice — Java, Spring Boot, Gradle, PostgreSQL & Docker

A learning project for building and operating a Java REST API with PostgreSQL and Docker Compose.

## Technology stack
- Java 17
- Spring Boot 3.4.5
- Gradle
- PostgreSQL 16
- Docker and Docker Compose v2

## Repository layout

```text
Java-gradle/
├── src/main/java/com/example/product/
│   ├── ProductApplication.java
│   ├── Product.java
│   ├── ProductRepository.java
│   ├── ProductService.java
│   └── ProductController.java
├── src/main/resources/application.properties
├── src/test/java/                 # Tests to be added
├── build.gradle
├── settings.gradle
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .gitignore
└── README.md
```

## 1. Prerequisites

Install:
- JDK 17+
- Git
- Docker Desktop (Windows/macOS) or Docker Engine + Compose plugin (Linux)
- IntelliJ IDEA or VS Code (optional)

Verify in a terminal:
```bash
java -version
git --version
docker --version
docker compose version
```

## 2. Clone the repository

**Run in:** a terminal, from the parent directory where you keep projects.

```bash
git clone https://github.com/Adasaridev/Java-gradle.git
cd Java-gradle
```

All Gradle and Docker Compose commands below should be run from the repository root, `Java-gradle/`.

Confirm location:
- macOS/Linux: `pwd`
- Windows PowerShell: `Get-Location`

## 3. Run with Docker Compose (recommended first run)

**Run in:** repository root. Start Docker Desktop / Docker Engine first.

```bash
docker compose up --build
```

This builds the Spring Boot image and starts the API and PostgreSQL. The first build downloads dependencies and container images, so it may take a few minutes.

Run in background instead:
```bash
docker compose up --build -d
```

Check services and logs:
```bash
docker compose ps
docker compose logs -f app
docker compose logs -f db
```

Stop containers:
```bash
docker compose down
```

Remove containers and database volume (deletes persisted local database data):
```bash
docker compose down -v
```

The API is published on port `8080`; PostgreSQL is published on port `5432`.

## 4. Run locally (optional)

The project currently does not include Gradle wrapper scripts. Install Gradle locally, then from the repository root:

```bash
gradle clean test
gradle bootRun
```

On Windows PowerShell, the same `gradle` commands work if Gradle is on PATH.

For local execution, PostgreSQL must be running and the application datasource settings must point to it. You can start only the database service with:
```bash
docker compose up -d db
```

## 5. Product REST API

Base URL: `http://localhost:8080`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/products` | List all products |
| GET | `/api/products/{id}` | Get one product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |

Example: create a product using curl (run from another terminal):

```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","description":"Developer laptop","price":1299.99,"quantity":5}'
```

List products:
```bash
curl http://localhost:8080/api/products
```

Get a product (replace `1` with the returned ID):
```bash
curl http://localhost:8080/api/products/1
```

Update a product:
```bash
curl -X PUT http://localhost:8080/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop Pro","description":"Updated model","price":1499.99,"quantity":3}'
```

Delete a product:
```bash
curl -X DELETE http://localhost:8080/api/products/1
```

## 6. Database configuration

Compose creates a PostgreSQL database named `productsdb` and stores its data in the named `postgres_data` volume. The app connects to the database using the Compose service hostname `db`.

For local learning only, Compose has default credentials. Before any shared or production deployment, set strong credentials using environment variables or a secret manager. Never commit real passwords or tokens.

## 7. Developer workflow

**Run in:** repository root.

```bash
git status
git switch -c feature/your-change
# edit files
gradle clean test
git diff
git add .
git commit -m "feat: describe your change"
git push -u origin feature/your-change
```

Open a Pull Request on GitHub and review it before merging to `main`.

## 8. Suggested CI/CD flow

1. Checkout source.
2. Set up JDK 17.
3. Run Gradle tests and build.
4. Build the Docker image.
5. Scan dependencies and image for vulnerabilities.
6. Publish the image after an approved merge.
7. Deploy with environment-specific configuration and secrets.
8. Run a post-deployment smoke test.

A CI/CD workflow has not been added yet.

## 9. Troubleshooting

| Issue | Action |
|---|---|
| Java not found | Install JDK 17+ and configure PATH / JAVA_HOME. |
| Docker daemon unavailable | Start Docker Desktop or Docker Engine. |
| Port 8080 already in use | Stop the process using the port or change the app port. |
| Database connection fails | Check `docker compose ps` and `docker compose logs db app`. |
| App container exits | Run `docker compose logs app` and inspect the first error. |
| Gradle not found | Install Gradle and ensure its `bin` directory is on PATH. |

## 10. Current project status

- [x] Gradle project settings and dependencies
- [x] Spring Boot application entry point
- [x] Product entity, repository, service, and CRUD controller
- [x] PostgreSQL connection configuration
- [x] Dockerfile and Docker Compose
- [x] Git and Docker ignore files
- [ ] Add automated unit/integration tests
- [ ] Add Gradle wrapper
- [ ] Run and verify build, tests, and Docker startup
- [ ] Add CI/CD workflow

**Note:** The source and deployment files have been committed to GitHub, but a successful build and live runtime test have not yet been performed. Please run the commands above and report any error output so it can be fixed.
