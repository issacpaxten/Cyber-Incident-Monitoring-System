# 🛡️ Cyber Incident Monitoring System

## Project Overview

The **Cyber Incident Monitoring System** is a full-stack solution designed to provide **real-time monitoring of cyber incidents** in India. It aggregates data from multiple sources—including social media (e.g., Twitter), news websites, and other relevant feeds—and leverages **machine learning** to classify incidents. The system generates actionable insights and reports to help stakeholders understand the nature and frequency of cyber incidents.

It consists of:

* A **backend** for data collection, processing, and storage.
* A **frontend** for visualizing data in an interactive dashboard.
* A **data pipeline** for continuous ingestion and processing of incidents.

---

## Features

* **Real-Time Incident Collection**: Collects data from social media, news, and other feeds.
* **Incident Classification**: Uses ML models to categorize cyber incidents.
* **Interactive Dashboard**: Visualizes incidents and trends in a user-friendly interface.
* **API Access**: Provides REST API endpoints for retrieving incident data and reports.
* **Configurable & Scalable**: Easily deployable in different environments with minimal setup.

---

## Technologies Used

### Frontend

* **React** – UI development
* **CSS & Bootstrap** – Styling and responsive design

### Backend

* **Flask** – REST API server
* **BeautifulSoup & Tweepy** – Web scraping and social media integration
* **MongoDB / PostgreSQL** – Data storage
* **Celery & Airflow** – Task scheduling and orchestration

### Machine Learning

* **scikit-learn** – Classification models
* **Pandas & NumPy** – Data processing
* **Pickle** – Model serialization

### Deployment

* **Docker** – Containerization
* **Kubernetes** – Orchestration (optional)
* **NGINX** – Reverse proxy
* **AWS / GCP** – Cloud deployment

---

## System Architecture

The system follows a **microservices-based architecture**:

1. **Frontend**: React application displaying incidents in real-time.
2. **Backend**: Flask API server handling requests and data processing.
3. **Data Pipeline**: Collects, processes, and stores incident data.
4. **Machine Learning**: Classifies incidents by type and severity.
5. **Database**: Stores raw and processed incident data.

---

## Setup Instructions

### Prerequisites

* [Node.js & npm](https://nodejs.org/) – Frontend
* Python 3.7+ – Backend
* Docker – Containerization
* Cloud account (AWS/GCP) – Optional for deployment

### Steps

1. **Clone the Repository**

   ```bash
   git clone https://github.com/your-username/cyber_incident_monitoring.git
   cd cyber_incident_monitoring
   ```

2. **Setup Backend**

   ```bash
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Setup Frontend**

   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure Environment Variables**

   * Copy `.env.example` to `.env` and set database credentials, API keys, etc.

5. **Run Backend**

   ```bash
   cd backend
   python app.py
   ```

6. **Run Frontend**

   ```bash
   cd ../frontend
   npm start
   ```

7. **Initialize Database**

   ```bash
   python backend/database/init_db.py
   ```

8. **Start Data Pipeline**

   ```bash
   python backend/data_pipeline/jobs/ingest_data.py
   ```

---

## Usage

* Access the web application at [http://localhost:3000](http://localhost:3000).
* Use the REST API endpoints:

| Method | Endpoint              | Description                  |
| ------ | --------------------- | ---------------------------- |
| GET    | `/api/incidents`      | Retrieve all incidents       |
| GET    | `/api/incidents/<id>` | Retrieve a specific incident |
| POST   | `/api/incidents`      | Add a new incident (testing) |

---

## Deployment

### Docker Compose (Local)

```bash
docker-compose up --build
```

### Cloud Deployment (AWS/GCP)

1. Build Docker image:

```bash
docker build -t cyber-incident-monitoring .
```

2. Push to container registry:

```bash
docker push cyber-incident-monitoring
```

3. Deploy with Kubernetes using manifests in `deployment/k8s/`.

---