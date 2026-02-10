# Flask Cloud Demo Application

A lightweight Python Flask web application designed for **cloud-native demonstrations**.  
It exposes system information and a real-time monitoring dashboard with live dials for CPU, memory, disk I/O, and process metrics.

This project is intentionally more substantial than a “hello world” app, while remaining simple enough to deploy quickly across containers, Kubernetes, and cloud platforms.

---

## 🎯 Purpose

This application is built for **demonstrations, workshops, and platform testing**, not as a reference architecture or production-grade system.

Typical use cases include:

- Docker & container demos
- Kubernetes deployments and scaling demos
- CI/CD pipeline examples
- Cloud hosting (Azure App Service, AKS)
- Monitoring, health checks, and autoscaling demonstrations

---

## 📸 Screenshot

![Application Screenshot](https://user-images.githubusercontent.com/14982936/30533171-db17fccc-9c4f-11e7-8862-eb8c148fedea.png)

---

## 📊 Project Status

![Last Commit](https://img.shields.io/github/last-commit/benc-uk/python-demoapp)
![Release Date](https://img.shields.io/github/release-date/benc-uk/python-demoapp)
![Latest Release](https://img.shields.io/github/v/release/benc-uk/python-demoapp)
![Commit Activity](https://img.shields.io/github/commit-activity/y/benc-uk/python-demoapp)

### Live Deployments

- **Azure App Service**  
  https://python-demoapp.azurewebsites.net/

- **Kubernetes**  
  https://python-demoapp.kube.benco.io/

---

## 🧰 Prerequisites

- Linux, macOS, or WSL
- Python **3.8+**
- Docker
- Azure CLI (optional, for Azure deployment)
- GNU Make

---