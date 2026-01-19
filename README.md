# lab5
Below is a **clean, exact, step-by-step guide to run Program-5**
❌ No extra theory
❌ No optional explanations
✅ Exactly matches your lab manual (including delete step)

---

# ✅ Program-5

## Demonstrate CI Integration by Running Jenkins in a Docker Container

---

## 🔹 Step 1: Ensure Docker & Docker Compose are Installed

```bash
docker --version
docker compose version
```

---

## 📁 Step 2: Create Project Directory

```bash
mkdir program-5
cd program-5
```

---

## 📄 Step 3: Create `Dockerfile`

```bash
nano Dockerfile
```

**Paste EXACT content:**

```dockerfile
FROM jenkins/jenkins:lts

# Switch to root user to install tools
USER root

# Install Docker inside Jenkins container
RUN apt-get update && apt-get install -y docker.io

# Switch back to Jenkins user
USER jenkins
```

Save → **CTRL + X → Y → Enter**

---

## 📄 Step 4: Create `docker-compose.yml`

```bash
nano docker-compose.yml
```

**Paste EXACT content:**

```yaml
version: '3.8'

services:
  jenkins:
    build: .
    container_name: jenkins-ci
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  jenkins_home:
```

Save and exit.

---

## 🏗️ Step 5: Build and Run Jenkins

```bash
docker compose up --build
```

---

## 🌐 Step 6: Access Jenkins

Open browser:

```
http://localhost:8080
```

✔️ Jenkins login page will appear

---

## 🗂️ Step 7: List Docker Images and Delete Image

```bash
docker images
docker image rm program5-jenkins:latest
```

---

## 📁 Final Project Structure

```
program-5/
│
├── Dockerfile
└── docker-compose.yml
```

---


Just say 👍
