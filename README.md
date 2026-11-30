
# Little by Little — Full-Stack Task Tracker

A clean, distraction-free task manager built to break daily work down into small, manageable steps. The application features a responsive React + TypeScript interface backed by a Spring Boot REST API, persisted in a serverless Neon PostgreSQL database, and automated with end-to-end CI/CD pipelines on GitHub Actions and Vercel.

- **Live Frontend:** [actions-hussain-frontend.vercel.app](https://actions-hussain-frontend.vercel.app)
- **Live Backend API:** [actions-hussain-backend.vercel.app/api/todos](https://actions-hussain-backend.vercel.app/api/todos)

---

## Architecture & Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite | Responsive task workspace with filtering, search, and progress tracking |
| **Backend** | Java 21, Spring Boot 4, Spring Data JPA | RESTful API with Hibernate schema validation and CORS configuration |
| **Database** | PostgreSQL 16 (Neon Serverless) + Flyway | Persistent task storage with versioned SQL schema migrations |
| **Containerization** | Docker, Docker Compose | Multi-stage builds for cloud deployment and local development parity |
| **CI/CD & Hosting** | GitHub Actions, Vercel | Path-filtered automated builds and zero-downtime deployments |

---

## Project Structure

```text
Actions-Hussain/
├── .github/workflows/
│   ├── deploy-backend.yml     # Automated Docker/Vercel backend deployment
│   └── deploy-frontend.yml    # Automated Vite production build & Vercel deploy
├── backend/
│   ├── src/main/java/com/example/todo/
│   │   └── WebConfig.java     # CORS origin patterns for Vercel & local dev
│   ├── src/main/resources/
│   │   ├── application.yaml   # Datasource, Flyway, JPA & Actuator settings
│   │   └── db/migration/      # Flyway SQL migration scripts
│   └── Dockerfile             # Multi-stage Maven + Eclipse Temurin 21 JRE image
├── frontend/
│   ├── src/App.tsx            # Task workspace UI & API client
│   └── .env.production        # Production API endpoint configuration
└── docker-compose.yml         # Local full-stack orchestration (DB + API + UI)
Key FeaturesTask Management: Create, update, toggle completion status, and delete tasks with real-time progress metrics.Database Schema Versioning: Uses Flyway migrations on startup so schema changes stay predictable across local Docker containers and Neon cloud instances.Path-Based CI/CD: GitHub Actions triggers independent backend (backend/**) and frontend (frontend/**) deployment pipelines on pushes to the hussain branch, avoiding unnecessary rebuilds.Local & Cloud Parity: Run the entire stack locally with Docker Compose or deploy seamlessly to Vercel with environment-injected configuration (VITE_API_URL and SPRING_DATASOURCE_*).Running LocallyOption 1: Using Docker Compose (Recommended)Clone the repository:Bashgit clone [https://github.com/husasin110/Actions-Hussain.git](https://github.com/husasin110/Actions-Hussain.git)
cd Actions-Hussain
Start PostgreSQL, Spring Boot, and the React frontend:Bashdocker compose up --build -d
Access the services:Frontend UI: http://localhost:5173Backend API: http://localhost:8080/api/todosOption 2: Manual Local SetupStart the Backend:Bashcd backend
./mvnw spring-boot:run
(Ensure PostgreSQL is running locally or export SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME, and SPRING_DATASOURCE_PASSWORD.)Start the Frontend:Bashcd frontend
npm install
npm run dev
Environment VariablesBackend (Vercel / Production)VariableDescriptionSPRING_DATASOURCE_URLJDBC connection string for Neon PostgreSQL (jdbc:postgresql://...&sslmode=require)SPRING_DATASOURCE_USERNAMEDatabase role usernameSPRING_DATASOURCE_PASSWORDDatabase role passwordFrontendVariableDescriptionVITE_API_URLBase URL of the deployed Spring Boot backend (defaults to http://localhost:8080 locally)API ReferenceMethodEndpointDescriptionGET/api/todosRetrieve all tasksPOST/api/todosCreate a new task (title, description)PUT / PATCH/api/todos/{id}Update task details or toggle completionDELETE/api/todos/{id}Delete a task by IDGET/actuator/healthApplication health statusAuthorSyed Mohammed Hussain JafriGitHub: @husasin110Docker Hub: hussain770
To add this straight to your repository from your EC2 terminal (`~/dockersession`) and push it to GitHub:

```bash
cat << 'EOF' > ~/dockersession/README.md
# paste the markdown above here
EOF
cd ~/dockersession && git add README.md && git commit -m "Add project README documentation" 
