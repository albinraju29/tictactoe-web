
---

# Tic Tac Toe Web Game (Docker + Kubernetes + Jenkins CI/CD)

## 🎯 Project Overview

This is a **Tic Tac Toe web game** developed using **Python Flask**.
The project demonstrates **full DevOps workflow**, including:

* Containerization using **Docker**
* Public deployment using **Kubernetes**
* Continuous Integration and Deployment using **Jenkins**
* Version control with **Git** and remote hosting on **GitHub**
* Cloud-ready infrastructure and automation

This project is designed to show **hands-on DevOps skills** for deploying web applications in a real-world scenario.

---

## 💻 Features

* Interactive **Tic Tac Toe** game playable in the browser
* Two-player game logic (X vs O) with win/draw detection
* Reset board functionality
* Responsive and simple **HTML/CSS UI**

---

## 🗂 Repository Structure

```
tictactoe-web/
│
├── app.py                   # Main Flask application
├── requirements.txt         # Python dependencies
├── Dockerfile               # Docker image configuration
├── Jenkinsfile              # Jenkins pipeline for CI/CD
├── k8s-deploy.yaml          # Kubernetes deployment & service
│
├── templates/
│   └── index.html           # HTML interface for the game
│
└── static/
    └── style.css            # CSS styling for the UI
```

---

## 🐳 Docker

**Docker** is used to **containerize** the application, making it portable and easy to deploy.

### Build Docker Image

```bash
docker build -t tictactoe .
```

### Run Locally

```bash
docker run -p 5000:5000 tictactoe
```

Open your browser: [http://localhost:5000](http://localhost:5000)

### Push to Docker Hub

```bash
docker tag tictactoe albinraju29/tictactoe:latest
docker push albinraju29/tictactoe:latest
```

Now the image is publicly available for Kubernetes or any other environment.

---

## ☸️ Kubernetes Deployment

**Kubernetes** is used to deploy the Dockerized app in a **clustered, cloud-ready environment**.

### Deploy Using YAML

```bash
kubectl apply -f k8s-deploy.yaml
```

### Verify Deployment

```bash
kubectl get pods
kubectl get svc
```

* **Deployment:** Manages the application replicas
* **Service:** Exposes the app to the outside world (type: LoadBalancer)

**Access Game:**

* **Minikube:** `minikube service tictactoe-service`
* **Cloud Cluster:** `http://<EXTERNAL-IP>`

---

## ⚙️ Jenkins CI/CD

**Jenkins** is used to automate the build, push, and deployment process:

### Jenkins Pipeline Workflow

1. **Clone GitHub Repo**: Jenkins pulls the latest code
2. **Build Docker Image**: Builds Docker image with `Dockerfile`
3. **Push Docker Hub**: Pushes image to Docker Hub
4. **Deploy to Kubernetes**: Applies `k8s-deploy.yaml` to update the cluster

### Jenkinsfile (Declarative Pipeline)

```groovy
pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-login')
        DOCKER_IMAGE = 'albinraju29/tictactoe'
    }

    stages {
        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/albinraju29/tictactoe-web.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:latest .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-login', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh """
                    echo $PASS | docker login -u $USER --password-stdin
                    docker push $DOCKER_IMAGE:latest
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yaml'
            }
        }
    }
}
```

✅ Once a **commit is pushed to GitHub**, Jenkins automatically rebuilds the image, pushes to Docker Hub, and deploys to Kubernetes.

---

## 📦 CI/CD Flow Diagram

```
GitHub → Jenkins → Docker Hub → Kubernetes → Browser
```

* **GitHub:** Stores source code
* **Jenkins:** Builds, tests, and automates deployment
* **Docker Hub:** Stores container image
* **Kubernetes:** Deploys container in cluster
* **Browser:** Public access to the web app

---

## 🔧 Tools & Technologies Used

* **Git & GitHub** – Version control
* **Python Flask** – Backend web framework
* **Docker** – Containerization
* **Kubernetes** – Deployment & orchestration
* **Jenkins** – CI/CD automation
* **Minikube / Cloud Cluster** – Local or cloud Kubernetes cluster

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/albinraju29/tictactoe-web.git
cd tictactoe-web
```

2. Build and run locally with Docker:

```bash
docker build -t tictactoe .
docker run -p 5000:5000 tictactoe
```

3. Push Docker image to Docker Hub:

```bash
docker tag tictactoe albinraju29/tictactoe:latest
docker push albinraju29/tictactoe:latest
```

4. Deploy on Kubernetes:

```bash
kubectl apply -f k8s-deploy.yaml
kubectl get svc
```

5. Open the **EXTERNAL-IP** to play Tic Tac Toe online 🌍

---

## 👨‍💻 Summary

This project is a **complete DevOps workflow demonstration**, covering:

* **Version control** with Git & GitHub
* **Containerization** with Docker
* **Orchestration & deployment** with Kubernetes
* **CI/CD pipeline automation** with Jenkins
* **Public access** via LoadBalancer or Minikube

It’s a **hands-on showcase** of modern DevOps practices for web applications.

---


