# Demo React CI/CD Pipeline

A small React app with a **Jenkins** pipeline (Build → Test → Deploy) and **Docker** support.

## What's Included

- **React app** (Vite + React 18) with a simple counter and tests
- **Dockerfile** – multi-stage build (Node for build, Nginx for serve)
- **Jenkinsfile** – declarative pipeline: Build → Test → Docker Build → Deploy

---

## Steps to run

### 1. Run the React app locally

From the project folder:

```bash
npm install
npm run dev
```

Open **http://localhost:5173**. To run tests: `npm run test`. To build for production: `npm run build`.

---

### 2. Run with Docker

From the project folder:

```bash
# Build the image
docker build -t demo-react-cicd .

# Run the container (app on port 8080)
docker run -d --name demo-react-app -p 8080:80 demo-react-cicd
```

Open **http://localhost:8080**.

To stop and remove:

```bash
docker stop demo-react-app
docker rm demo-react-app
```

---

### 3. Run the Jenkins pipeline

**Prerequisites:** Jenkins installed, Docker installed and available to the Jenkins agent (e.g. same machine or agent with Docker).

1. In Jenkins: **New Item** → name (e.g. `demo-react-cicd`) → **Pipeline** → OK.
2. Under **Pipeline**:
   - **Definition:** *Pipeline script from SCM*
   - **SCM:** Git  
   - **Repository URL:** your repo (or use a **Pipeline script** and paste the `Jenkinsfile` content if no Git).
   - **Script Path:** `Jenkinsfile`
3. **Save** → **Build Now**.

The pipeline will: build the app → run tests → build the Docker image → deploy the container. After a successful run, the app is at **http://localhost:8080** (on the machine where the agent ran).

**If Jenkins runs in Docker** and must build images, start Jenkins with Docker socket access:

```bash
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
```

Get the initial admin password: `docker logs <container_id>`.

---

## Quick Start (Local)

```bash
# Install and run
npm install
npm run dev          # http://localhost:5173
npm run build        # production build
npm run test         # run tests
npm run preview      # preview production build
```

---

## Docker Basics

### 1. Building an image

A **Dockerfile** defines how to build an image. This project uses two stages:

- **Stage 1 (builder):** `node:20-alpine` – installs deps and runs `npm run build`
- **Stage 2:** `nginx:alpine` – copies `dist/` from stage 1 and serves it on port 80

```bash
# Build image (from project root)
docker build -t demo-react-cicd .

# List images
docker images
```

### 2. Running a container

A **container** is a running instance of an image.

```bash
# Run in foreground (Ctrl+C to stop)
docker run -p 8080:80 demo-react-cicd

# Run in background (detached)
docker run -d --name demo-react-app -p 8080:80 demo-react-cicd

# Open http://localhost:8080
```

### 3. Useful Docker commands

| Command | Description |
|--------|-------------|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <name>` | Stop a container |
| `docker rm <name>` | Remove a container |
| `docker logs <name>` | View container logs |
| `docker rmi <image>` | Remove an image |

### 4. `.dockerignore`

Reduces build context and keeps images smaller by excluding `node_modules`, `dist`, `.git`, etc.

---

## Jenkins Pipeline

### Pipeline stages

1. **Build** – `npm ci` and `npm run build`
2. **Test** – `npm run test`
3. **Docker Build** – `docker build -t demo-react-cicd:latest .`
4. **Deploy** – stop/remove old container, run new one on port 8080

### Setup in Jenkins

1. **Install Jenkins** (e.g. local, Docker, or cloud).
2. **Ensure Docker is available** to the Jenkins agent (Docker installed, agent can run `docker`).
3. **New Pipeline job:**
   - **Pipeline** → Definition: **Pipeline script from SCM**
   - SCM: **Git**, repo URL, branch
   - Script Path: `Jenkinsfile`
4. **Run** the job; it will build, test, build the image, and deploy the container.

### Running Jenkins in Docker (optional)

```bash
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
```

Use `-v /var/run/docker.sock:/var/run/docker.sock` so the container can run Docker (Docker-out-of-Docker style). Initial admin password: check logs with `docker logs <container_id>`.

---

## Project layout

```
.
├── Jenkinsfile          # Pipeline: build → test → docker build → deploy
├── Dockerfile           # Multi-stage: Node build, Nginx serve
├── .dockerignore
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── App.css
    ├── App.test.jsx
    └── index.css
```

---

## Optional: push image to a registry

In the Jenkinsfile you can add a stage to push the image:

```groovy
stage('Push Image') {
    steps {
        sh 'docker tag demo-react-cicd:latest your-registry.io/demo-react-cicd:latest'
        withCredentials([usernamePassword(credentialsId: 'docker-registry', ...)]) {
            sh 'docker push your-registry.io/demo-react-cicd:latest'
        }
    }
}
```

Configure `credentialsId` and registry URL in Jenkins.
