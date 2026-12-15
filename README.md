
<div align="center">

# 🎬 CineMatch — Movie Recommender System

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.42+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLite%20%7C%20PostgreSQL-SQLAlchemy-lightgrey?style=for-the-badge)

**A full-stack movie recommendation engine powered by Cosine Similarity, FastAPI, and Streamlit.**

![CineMatch Banner](img/movie-recommendation-system.jpg)

</div>

---

## 📖 Overview

**CineMatch** uses the [MovieLens 100k dataset](https://grouplens.org/datasets/movielens/100k/) to generate personalized movie recommendations based on user ratings. Beyond serving recommendations, the application tracks user engagement by logging recommendation clicks in a relational database and allows users to expand the catalog by adding new movies via a REST API.

---

## ✨ Key Features

* **🧠 Content/Collaborative Filtering:** Generates accurate movie suggestions using **Cosine Similarity** (`scikit-learn`).
* **📊 Real-Time Click Tracking:** Logs every click on recommended titles and calculates click-through percentages.
* **⚡ High-Performance Backend:** Built with **FastAPI**, **SQLAlchemy**, and **Pydantic** with auto-generated Swagger documentation.
* **🎨 Interactive UI:** Clean **Streamlit** frontend to search titles, explore recommendations, and register new movies.
* **🐳 Containerized Architecture:** Fully dockerized services orchestrated seamlessly with **Docker Compose**.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Front-End
        direction TB
        User[/Select a Movie/]
    end

    subgraph Back-End
        direction LR
        Recommender(Recommends<br>Similar Movies) --> Return_Recommendations
    end

    subgraph Saving-to-DB
        direction LR
        Click_Recom[Click on<br>Recommendation] --> |Saves Click<br>Counts to DB| DB[(SQLite / PostgreSQL)]
        style DB fill:#2b2d42,stroke:#8d99ae,color:#fff
    end

    subgraph Add-New-Movie
        direction TB
        Front_End[/Front End<br>Movie Not Listed/] --> |User Adds<br>New Movie to DB| DB
    end

    Front-End --> Back-End --> Saving-to-DB

```

---

## 📂 Project Structure

```text
CineMatch/
├── backend/                     # FastAPI backend service
│   ├── myapp/                   # Application package
│   │   ├── __init__.py
│   │   ├── main.py              # API routes & FastAPI initialization
│   │   ├── database.py          # Database connection & session setup
│   │   ├── models.py            # SQLAlchemy ORM models
│   │   ├── recommender.py       # Cosine similarity recommendation engine
│   │   └── schemas.py           # Pydantic request/response schemas
│   ├── sql_load.py              # Database seeding & initialization script
│   ├── requirements.txt         # Backend Python dependencies
│   └── Dockerfile.backend       # Backend container configuration
├── img/                         # README assets & screenshots
├── streamlit_app.py             # Streamlit frontend application
├── requirements.txt             # Frontend Python dependencies
├── Dockerfile                   # Frontend container configuration
└── docker-compose.yml           # Multi-container orchestration

```

---

## 🚀 Getting Started

### Prerequisites

* **Docker & Docker Compose** *(Recommended)*
* **Python 3.12+** *(If running locally without Docker)*

### Option 1: Run with Docker Compose (Recommended)

1. **Clone the repository:**
```bash
git clone [https://github.com/Rakshi1808/CineMatch.git](https://github.com/Rakshi1808/CineMatch.git)
cd CineMatch

```


2. **Build and start the containers:**
```bash
docker-compose up --build

```


> **What this does:** Builds the FastAPI (`Dockerfile.backend`) and Streamlit (`Dockerfile`) images, initializes the database via `sql_load.py`, and links both services on an internal Docker network.


3. **Access the applications:**
* **Frontend (Streamlit):** [http://localhost:8501](http://localhost:8501)
* **Backend API (Swagger Docs):** [http://localhost:8000/docs](http://localhost:8000/docs)



---

### Option 2: Run Locally (Without Docker)

1. **Clone the repository:**
```bash
git clone [https://github.com/Rakshi1808/CineMatch.git](https://github.com/Rakshi1808/CineMatch.git)
cd CineMatch

```


2. **Start the FastAPI Backend:**
```bash
cd backend
python -m venv env
source env/bin/activate      # On Windows: .\env\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
uvicorn myapp.main:app --reload

```


*The API will run at `http://localhost:8000`.*
3. **Start the Streamlit Frontend (in a new terminal):**
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py

```


*The UI will open at `http://localhost:8501`.*

---

## 🔌 API Endpoints

Explore and test all endpoints interactively at `http://localhost:8000/docs`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check / welcome message |
| `GET` | `/recommend/?movie=<movie_name>` | Returns top similar movie recommendations |
| `POST` | `/click/?movie_id=<movie_id>` | Registers a user click for a recommended movie |
| `GET` | `/click_stats/?movie_id=<movie_id>` | Retrieves click count and click percentage stats |
| `POST` | `/add_movie/` | Adds a new movie entry to the database via JSON payload |

---

## 🖼️ Application Preview

---

## 🛠️ Troubleshooting

* **New movies don't appear in recommendations:** The recommendation matrix is cached in memory on startup. Restart the backend or implement a cache-refresh hook after calling `/add_movie/`.
* **Container connection refused:** Ensure `API_URL` inside `streamlit_app.py` points to `"http://backend:8000"` when running via Docker Compose, and `"http://localhost:8000"` when running locally.
* **Module import errors:** Verify that your working directory is inside `backend/` when launching `uvicorn`, or check that `PYTHONPATH` is set properly in `Dockerfile.backend`.

---

## 👩‍💻 Author

**Amagragonda Rakshitha Goud**

* GitHub: [@Rakshi1808](https://www.google.com/search?q=https://github.com/Rakshi1808)
