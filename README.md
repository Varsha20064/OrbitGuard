# OrbitGuard AI - Complete 10-Module Space Safety System

## AI-Based Satellite Collision Detection & Solar Flare Alert System

This project implements a comprehensive AI-powered system for monitoring space safety, detecting potential satellite collisions, and alerting about solar flare events. It's designed as a multi-module solution, integrated and runnable within a Google Colab environment, with a focus on real-time data processing, predictive analytics, and actionable insights.

## Key Features

-   **Data Collection (M1):** Gathers real-time and historical data from sources like CelesTrak (for satellite TLEs), NASA DONKI (for solar flares), and NOAA SWPC (for space weather). Includes robust fallback mechanisms for cached data.
-   **Data Preprocessing (M2):** Cleans, transforms, and engineers features from raw satellite and solar data. This includes orbital propagation via SGP4, normalization, and time-series feature creation.
-   **Collision Prediction (M3):** Employs a hybrid machine learning approach combining LSTM for trajectory prediction and an Ensemble (Random Forest + XGBoost) model for collision risk assessment. Includes advanced analytics for identifying high-risk conjunctions and synthetic data generation for balanced training.
-   **Solar Flare Detection (M4):** Utilizes a Neural Network classifier to predict solar flare classes (A, B, C, M, X) and Isolation Forests for anomaly detection in satellite telemetry and solar flux data. Includes LSTM for solar flux forecasting.
-   **AI Agent Decision Engine (M5):** A rule-based AI agent that screens collision and solar data, generates alerts based on predefined criteria, prioritizes them by severity, and includes self-monitoring and adaptive learning mechanisms.
-   **Real-Time Monitoring (M6):** Simulates a real-time telemetry stream, processing data ticks, and analyzing risk trends (rising, falling, steady).
-   **Alert & Notification (M7):** Dispatches categorized alerts (Critical, High, Medium, Low) through simulated channels (email, SMS, push, etc.) with enhanced action suggestions and color-coded severity.
-   **Visualization Dashboard (M8):** Features an interactive Plotly dashboard with multiple charts including a 3D orbital globe, solar weather timeline, collision risk analysis, model training curves, and an active alert table.
-   **Database Module (M9):** Integrates with SQLite to store and manage all operational data, including satellites, conjunctions, solar events, alerts, and prediction history. Designed for easy migration to enterprise-grade databases like MongoDB or PostgreSQL.
-   **API Integration & Reporting (M10):** Exports trained models for deployment, generates a FastAPI backend application (`app.py`), and compiles a comprehensive final report (`report.md`) detailing system performance and current status.
-   **Enhanced Visualizations (M8.1, M8.2, M8.3):** Provides an advanced interactive 3D orbital visualization with satellite paths and risk highlighting, a detailed satellite information panel, and an AI prediction and status summary.
-   **Risk Aggregation & Overall Threat Level (M5.1):** Dynamically calculates an overall mission threat level (Nominal, Elevated, High, Critical) based on aggregated alert risks and real-time solar impact factors.
-   **FastAPI, Docker, CI/CD, & Cloud Deployment (M10.1, M10.2, M10.3, M10.4):** Outlines the steps for deploying the FastAPI application using Docker for containerization, and conceptualizes a CI/CD pipeline for automated cloud deployment (e.g., Google Cloud Run, Kubernetes).

## Project Structure

The project is organized into modular cells within the Google Colab notebook, each representing a distinct functional module. Key outputs include:

-   `orbitguard.db`: SQLite database containing all processed data and alerts.
-   `app.py`: FastAPI application for exposing prediction and classification endpoints.
-   `requirements.txt`: Python package dependencies.
-   `Dockerfile`: Configuration for building a Docker image of the FastAPI application.
-   `report.md`: A markdown report summarizing the system's performance and current state.
-   `.h5` and `.pkl` files: Exported machine learning models and scalers.

## Getting Started

### 1. Environment Setup

This project is designed to run in Google Colab. Simply open the `.ipynb` file in Colab.

### 2. Run All Modules

Go to `Runtime > Run all` in Google Colab. The notebook will:

-   Install all necessary dependencies.
-   Fetch and preprocess data.
-   Train all machine learning models.
-   Simulate the AI agent decision process and real-time monitoring.
-   Generate interactive visualizations.
-   Populate the SQLite database.
-   Export models, generate the FastAPI `app.py`, `requirements.txt`, `Dockerfile`, and `report.md`.

**Total time:** Approximately 8 minutes.

### 3. Local Deployment (FastAPI with Uvicorn)

To run the generated FastAPI application locally:

1.  **Download project artifacts:** After running the Colab notebook, download `app.py`, `requirements.txt`, `Dockerfile`, and all generated model files (`.h5`, `.pkl`).
2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate # On Windows: .\venv\Scripts\activate
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Run the FastAPI application:**
    ```bash
    uvicorn app:app --host 0.0.0.0 --port 8000
    ```
    The API will be accessible at `http://0.0.0.0:8000`.

### 4. Docker Deployment

To containerize the application using Docker:

1.  Ensure you have Docker installed.
2.  Navigate to the directory containing the `Dockerfile`, `app.py`, `requirements.txt`, and your exported model files.
3.  **Build the Docker image:**
    ```bash
    docker build -t orbitguard-ai:latest .
    ```
4.  **Run the Docker container:**
    ```bash
    docker run -p 8000:8000 orbitguard-ai:latest
    ```
    The API will be accessible at `http://localhost:8000`.

### 5. Cloud Deployment (Conceptual)

For production, the Docker image can be deployed to various cloud platforms:

-   **Google Cloud Run:** For serverless container deployment.
-   **Google Kubernetes Engine (GKE):** For managed Kubernetes clusters and scalable deployments.
-   **Other container services:** AWS ECS, Azure Container Instances, etc.

A CI/CD pipeline (e.g., using GitHub Actions, Google Cloud Build) could automate building the Docker image, pushing it to a container registry, and deploying it to the chosen cloud service upon code changes.

## Generated Reports and Models

Upon completion, the Colab notebook will generate a `report.md` file containing a summary of the system's performance, current alerts, and key metrics. All trained models (`model_lstm_trajectory.h5`, `model_solar_classifier.h5`, `model_rf.pkl`, `model_xgb.pkl`, etc.) are saved in the working directory, ready for integration into the FastAPI service.

## Contact

For any questions or suggestions, please open an issue in the GitHub repository.

---
**OrbitGuard AI: _AI-Powered Space Safety System_** -- Developed in Google Colab.
```
