<div align="center">

# Home Price Suite - Bangalore Real Estate Valuation

**A full-stack machine learning application that predicts real estate prices across Bangalore using Scikit-learn, Flask, Docker, and AWS EC2**

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Linear%20Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST%20API-000000?style=for-the-badge&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-AWS%20EC2-009639?style=for-the-badge&logo=nginx&logoColor=white)

</div>

---

![Home Price Suite System Architecture](Home-Prices-Suite.jpg)

> **Live Deployments:**
> * **Production API & App:** [home-prices-api.duckdns.org](https://home-prices-api.duckdns.org/)

---

## Verified scope and validation

- **Functional / data scope:** The committed [Bengaluru housing CSV](model/bengaluru_house_prices.csv) contains **13,320 data rows** before cleaning. The fitted [feature schema](server/artifacts/columns.json) contains 244 input columns (3 numeric inputs and 241 location indicators).
- **Automated validation:** 10 pytest tests passed ([GitHub Actions run, 2026-12-18](https://github.com/Shashank17singh/Home-Prices-Suite/actions/runs/50376107661), commit `85bfcaf`). No measured statement or branch coverage percentage was verified.
- **Measurement limits:** The row count is the raw file, not the number used to fit the model. No independently reproduced held-out error or request-latency measurement is available in this audit.

## Overview

Home Price Suite provides data-driven residential real estate valuation across Bangalore neighborhoods. The system pairs an optimized Scikit-learn Linear Regression model with a Flask REST API and an interactive browser frontend. By engineering location one-hot encodings, square footage normalization, and room count parameters, the platform delivers valuation estimates in Lakh Rupees for prospective buyers and real estate professionals.

---

## Architecture Overview

```mermaid
graph TD
    subgraph "Frontend"
    A[Browser / Client]
    end

    subgraph "AWS EC2 Deployment"
    B(Nginx Reverse Proxy)
    C[Docker Container: Flask API]
    D(Scikit-Learn Model)
    end

    A -->|HTTP Requests| B
    B -->|Proxy Pass| C
    C -->|Feature Engineering| D
    D -->|Price Prediction| C
    C -->|JSON Response| B
    B -->|Serve Results| A

    classDef io fill:#f9f0ff,stroke:#8a2be2,stroke-width:2px,color:#000;
    classDef core fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef logic fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000;

    class A io;
    class B,C core;
    class D logic;
```

---

## Features

| Feature | Description |
| ------- | ----------- |
| **Machine Learning Engine** | Custom-trained Scikit-Learn Linear Regression model for price estimation |
| **RESTful API** | Structured JSON endpoints consumable by web, mobile, or third-party integrations |
| **Responsive Web Interface** | Interactive client UI built with HTML5, CSS3, and jQuery |
| **Reverse Proxy Routing** | Production Nginx configuration handling SSL termination and API forwarding |
| **Automated CI/CD** | GitHub Actions workflow automating remote container builds and deployments to AWS EC2 |

---

## Technology Stack

| Component | Technology |
| --------- | ---------- |
| Machine Learning | Scikit-Learn, NumPy, Pandas |
| Backend API | Python, Flask, Gunicorn |
| Frontend | HTML5, CSS3, JavaScript (jQuery) |
| Web Server | Nginx |
| DevOps & Cloud | Docker, Docker Compose, AWS EC2, GitHub Actions |
| Testing & Linting | pytest, ruff |

---

## Project Structure

```
Home-Prices-Suite/
├── client/                 # HTML/CSS/JS frontend application
├── model/                  # Training notebooks, raw datasets, and pickle artifacts
├── nginx_files/            # Nginx server configuration templates
├── server/                 # Flask REST service (server.py, util.py)
├── tests/                  # Automated pytest suite
│   ├── conftest.py
│   └── test_prices.py
├── docker-compose.yml      # Multi-container orchestration
├── Dockerfile              # Flask application container definition
├── requirements.txt        # Server Python dependencies
└── README.md
```

---

## Setup and Installation

### Prerequisites

- Python 3.10+
- Docker and Docker Compose (Recommended) OR Python 3.x and Nginx

### 1. Run with Docker (Recommended)

```bash
git clone https://github.com/Shashank17singh/Home-Prices-Suite.git
cd Home-Prices-Suite

docker-compose up -d --build
```

The API service will start on `http://localhost:5000`.

### 2. Manual Local Setup

```bash
git clone https://github.com/Shashank17singh/Home-Prices-Suite.git
cd Home-Prices-Suite/server
pip install -r requirements.txt
python server.py
```

### 3. Nginx Configuration

To serve the frontend and route `/api/` traffic to Flask:

```nginx
server {
    listen       80;
    server_name  localhost;

    location / {
        root   "/path/to/Home-Prices-Suite/client";
        index  app.html index.html index.htm;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000;
    }
}
```

---

## API Documentation

### `GET /get_location_names`

Returns all supported Bangalore neighborhoods.

**Response**

```json
{
  "locations": ["1st Phase JP Nagar", "Electronic City", "Whitefield", "..."]
}
```

### `POST /predict_home_price`

Calculates the estimated price in Lakh Rupees.

**Form Data Parameters**

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `total_sqft` | float | Total square footage |
| `bhk` | int | Number of bedrooms |
| `bath` | int | Number of bathrooms |
| `location` | string | Neighborhood name |

**Response**

```json
{
  "estimated_price": 201.99
}
```

---

## Running the Tests

Execute the unit test suite:

```bash
pytest tests/
```

Run static code analysis:

```bash
ruff check .
```

---

## Deployment

The platform is containerized using Docker and deployed on an AWS EC2 instance:

```bash
docker-compose up -d --build
```

Live deployment is accessible at [home-prices-api.duckdns.org](https://home-prices-api.duckdns.org/).

Continuous Deployment is managed through `.github/workflows/deploy.yml`, which triggers on pushes to `main`, pulls the latest commit on EC2 via SSH, and restarts the container stack.

---

## Operational Considerations & Limitations

- **Geographic Domain Calibration**: The regression models are calibrated on residential transactions within the Bangalore metropolitan region; applying the valuation engine to other real estate markets requires localized training data.
- **Outlier Filtering Boundaries**: Data cleaning pipelines filter extreme property configurations (such as anomalous square-footage-to-BHK ratios) to preserve regression stability.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
