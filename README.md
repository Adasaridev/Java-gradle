# Product Microservice — Java, Spring Boot, Gradle, PostgreSQL & Docker

A learning project for building and operating a Java REST microservice with a PostgreSQL database and Docker Compose. This guide is written as a practical developer/DevOps handover: it explains prerequisites, the working directory for each command, local execution, container execution, verification, and troubleshooting.

> **Current implementation status:** The repository currently contains the initial source-directory placeholders. The Gradle build, Java application, tests, Dockerfile, and Compose configuration are planned but have not yet been added. Commands in sections 5–7 are therefore run after those implementation files are committed.

## 1. Target architecture

The intended request flow is:

```text
Developer / API client
        |
        v
Spring Boot Product REST API (port 8080)
        |
        v
PostgreSQL database (internal Docker network)
```

Technology stack:
- Java 17 or later
- Spring Boot 3.x
- Gradle
- PostgreSQL
- Docker Engine / Docker Desktop and Docker Compose v2
- Git and GitHub

## 2. Repository structure

Planned project layout:

```text
Java-gradle/
├── src/
│   ├── main/
│   │   ├── java/com/example/product/   # Product API application code
│   │   └── resources/                  # Application configuration
│   └── test/
│       └── java/com/example/           # Unit/integration tests
├── build.gradle                        # Gradle dependencies and build tasks
├── settings.gradle                     # Gradle project name
├── gradlew                             # Gradle wrapper (Unix)
├── gradlew.bat                         # Gradle wrapper (Windows)
├── gradle/wrapper/                     # Wrapper configuration
├── Dockerfile                          # Application image build
├── compose.yaml                        # Application + PostgreSQL services
├── .dockerignore
├── .gitignore
└── README.md
```

The layout above describes the intended end state; files not yet present will be added during implementation.

## 3. Prerequisites — install and verify

Install the following on your development machine:

| Tool | Purpose | Verify |
|---|---|---|
| Git | Clone and version-control the repository | `git --version` |
| JDK 17+ | Compile and run Java | `java -version` |
| Docker | Build and run containers | `docker --version` |
| Docker Compose v2 | Run multiple services | `docker compose version` |
| IntelliJ IDEA or VS Code | Optional IDE | Open the repository folder |

Docker Desktop is a convenient option on Windows and macOS. On Linux, install Docker Engine and the Compose plugin.

## 4. Clone the repository

**Where to run:** Open PowerShell (Windows), Terminal (macOS/Linux), or your IDE terminal. Choose a parent directory where you keep projects. Do not run the clone command from inside another Git repository.

```bash
git clone https://github.com/Adasaridev/Java-gradle.git
cd Java-gradle
```

**Confirm your working directory:**

macOS/Linux:
```bash
pwd
ls -la
```

Windows PowerShell:
```powershell
Get-Location
Get-ChildItem -Force
```

You should be inside the `Java-gradle` repository root. Run Gradle and Docker Compose commands from this directory unless a step explicitly says otherwise.

## 5. Build and run locally (after implementation)

Once the Gradle wrapper, build files, and Spring Boot entry point have been added:

**Where to run:** Repository root, `Java-gradle/`.

macOS/Linux:
```bash
./gradlew clean build
./gradlew bootRun
```

Windows PowerShell:
```powershell
.\gradlew.bat clean build
.\gradlew.bat bootRun
```

- `clean build` removes previous build output, compiles the project, runs tests, and packages the application.
- `bootRun` starts the Spring Boot application from source.
- The intended application port is `8080`; the actual health/API paths will be documented after they are implemented.

Stop the application with **Ctrl+C** in the terminal running it.

## 6. Run the application and database with Docker Compose (after implementation)

**Where to run:** Repository root, `Java-gradle/`. Ensure Docker Desktop / Docker Engine is running first.

Build the image and start services:
```bash
docker compose up --build
```

Start in detached/background mode:
```bash
docker compose up --build -d
```

Inspect running services:
```bash
docker compose ps
```

Follow service logs:
```bash
docker compose logs -f
```

Follow only the application logs (service name will be confirmed in `compose.yaml`):
```bash
docker compose logs -f app
```

Stop and remove containers/network:
```bash
docker compose down
```

Remove containers, network, and named volumes (this deletes persisted database data):
```bash
docker compose down -v
```

> **Data warning:** Do not use `docker compose down -v` if you need to keep the local PostgreSQL data.

## 7. Verify the deployment

After the API endpoint and health-check route are implemented, verify the service from a second terminal on your computer. For example, if a health endpoint is configured at `/actuator/health`:

```bash
curl http://localhost:8080/actuator/health
```

If that endpoint is not configured, use the actual health/API path documented by the application. Also verify:
1. `docker compose ps` shows the expected services running.
2. Application logs show successful startup and database connection.
3. The Product API returns the expected HTTP response.
4. A created product can be retrieved again, confirming database persistence.

API paths and example request payloads will be added once the controller is implemented.

## 8. Configuration and secrets

The application will receive database connection details through environment variables. The Compose configuration will define the database host as the PostgreSQL service name on the internal Compose network; inside a container, `localhost` refers to that same container, not the database container.

Security practices:
- Never commit real passwords, tokens, or API keys.
- Use a local `.env` file only if the Compose configuration is designed to load it.
- Add `.env` to `.gitignore`.
- Commit an `.env.example` with placeholder values only.
- Use managed secrets rather than plain-text credentials in production.

## 9. Git workflow for developers

**Where to run:** Repository root.

Check the working tree:
```bash
git status
```

Create a feature branch:
```bash
git switch -c feature/your-change
```

After making a focused change, review and commit:
```bash
git diff
git add .
git commit -m "feat: describe your change"
```

Push the branch:
```bash
git push -u origin feature/your-change
```

Open a Pull Request on GitHub. Review the changes and ensure automated checks pass before merging to `main`.

## 10. Suggested CI/CD pipeline

A practical pipeline for this repository should run on each Pull Request and main-branch update:

1. Checkout source code.
2. Set up the supported JDK.
3. Run `./gradlew clean test` (Windows runner: `gradlew.bat clean test`).
4. Run `./gradlew build`.
5. Build the Docker image.
6. Optionally scan dependencies and the container image for vulnerabilities.
7. Publish the image to a container registry after approved merges.
8. Deploy to the target environment using environment-specific configuration and secrets.
9. Run a post-deployment health check.

CI/CD automation is a future enhancement; no pipeline configuration is present yet.

## 11. Troubleshooting

| Problem | What to check |
|---|---|
| `java` command not found | Install JDK 17+; configure `JAVA_HOME` and PATH; reopen the terminal. |
| Gradle wrapper not found | Confirm you are at repository root and wrapper files have been added. |
| Permission denied for `./gradlew` | On macOS/Linux, run `chmod +x gradlew` once the wrapper exists. |
| Docker daemon unavailable | Start Docker Desktop or the Docker Engine service. |
| Port 8080 already in use | Stop the process using the port or configure another application port. |
| Database connection refused | Check PostgreSQL container status, service name, credentials, and application logs. |
| Container exits immediately | Run `docker compose ps -a` and `docker compose logs` to inspect the failure. |

## 12. Implementation checklist

- [ ] Add Gradle settings/build files and Gradle wrapper.
- [ ] Add Spring Boot application entry point.
- [ ] Implement Product entity/model, repository, service, and REST controller.
- [ ] Configure PostgreSQL connectivity and schema management.
- [ ] Add unit and integration tests.
- [ ] Add Dockerfile and Compose configuration.
- [ ] Add `.gitignore`, `.dockerignore`, and safe environment example.
- [ ] Verify local build, tests, API behavior, and Docker startup.
- [ ] Add API examples and health-check instructions.
- [ ] Add CI/CD workflow.

---

**Maintainer note:** Keep this README aligned with the actual project. When ports, service names, endpoints, environment variables, or commands change, update this document in the same Pull Request.
