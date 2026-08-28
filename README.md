# 🌿 Aura — Lifestyle Coach Portal

A modern, high-performance, and responsive web landing page and portal backend for a Lifestyle Coaching practice. Built with **Flask**, **Gunicorn**, and **modern CSS/HTML5**, containerized with **Docker** for seamless deployment.

---

## 📱 Features

* **Fully Responsive Design:** Fluid layouts supporting Desktops, Laptops, iPads/Tablets, and Mobile screens.
* **Modern UI/UX:** Clean typography, interactive FAQ accordion, smooth scrolling, and mobile drawer navigation powered by Lucide icons.
* **Lightweight Backend:** Flask application with environment-based configuration and health-check monitoring endpoint.
* **Production-Ready:** Containerized via Docker using multi-worker Gunicorn and non-root security principles.

---

## 📁 Project Structure

```text
gcp-demo-site-01/
│
├── templates/
│   └── index.html          # Frontend responsive landing page
├── .dockerignore           # Docker build ignore list
├── Dockerfile              # Container definition (Python 3.11-slim)
├── app.py                  # Flask application entry point
├── cleanup.sh              # cleanup shell script
├── deploy.py               # Deployment shell script
├── redeploy.py             # Re-deployment shell script
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## 🚀 Quick Start (Local Setup)

### 1. Prerequisites
* Python 3.11+
* pip

### 2. Installation

Clone the repository and navigate into the project root:

```bash
cd lifestyle_portal
```

Create and activate a virtual environment:

```bash
# On Linux / macOS / WSL
python3 -m venv venv
source venv/bin/activate

# On Windows (CMD / PowerShell)
python -m venv venv
.\venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Run Locally

* **Development Mode (Auto-reloading):**
  ```bash
  python app.py
  ```

* **Production Mode (Gunicorn - Linux/macOS):**
  ```bash
  gunicorn -w 4 -b 0.0.0.0:5000 app:app
  ```

Visit `http://localhost:5000` in your browser.

---

## 🐳 Docker Deployment

### 1. Build the Docker Image

```bash
docker build -t lifestyle-portal .
```

### 2. Run the Container

```bash
docker run -d -p 5000:5000 --name lifestyle-app lifestyle-portal
```

The application is now accessible at `http://localhost:5000`.

---

### 3. Monitoring & Deployment Logs

Use these commands to inspect, follow, and debug container runtime logs:

* **Follow live logs in real time:**
  ```bash
  docker logs -f lifestyle-app
  ```

* **View the last 100 log lines:**
  ```bash
  docker logs --tail 100 lifestyle-app
  ```

* **Stream live logs with exact timestamps:**
  ```bash
  docker logs -f -t lifestyle-app
  ```

* **View logs generated in the last 10 minutes:**
  ```bash
  docker logs --since 10m lifestyle-app
  ```

* **Inspect errors only (filtering stderr):**
  ```bash
  docker logs lifestyle-app 2>&1 | grep -i "error"
  ```

---

### 4. Container Management

```bash
# Check container status
docker ps -a --filter "name=lifestyle-app"

# Stop container
docker stop lifestyle-app

# Restart container
docker restart lifestyle-app

# Remove container
docker rm lifestyle-app
```

---


### 5. Deployment script(on cloud run)

```
# Make the script executable
chmod +x cleanup.sh

# Run deployment command
./deploy.sh
```

---


### 6. Re-deployment script(on cloud run)

```
# Make the script executable
chmod +x redeploy.sh

# Run re-deployment command
./redeploy.sh
```

---


### 7. Cleanup script(on cloud run)

```
# Make the script executable
chmod +x cleanup.sh

# Run cleanup command
./cleanup.sh
```

---



## 🔌 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the main landing page |
| `GET` | `/health` | Service health status check |

---

## ⚙️ Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `5000` | Port on which the application serves requests |
| `FLASK_DEBUG` | `False` | Enables development debugging and live-reloading |
| `SECRET_KEY` | *(Generated string)* | Encryption key for session management |

---

## 📄 License

This project is licensed under the MIT License — see the LICENSE file for details.
