# Civitas-
# CIVITAS – Intelligent Urban Planning & Architectural Simulation Platform

**Building Better Places for People**

CIVITAS is an intelligent urban planning platform that uses real-world geospatial and satellite data to analyse cities, identify environmental and infrastructure challenges, assess land suitability, and generate sustainable planning recommendations.

It enables architects, urban planners, government bodies, and developers to visualise existing urban conditions, explore proposed developments, and make informed decisions through interactive 2D and 3D city simulations.

---

## 🌍 Problem Statement

Rapid urbanisation creates challenges such as rising urban temperatures, declining green spaces, unplanned construction, poor infrastructure accessibility, and inefficient land utilisation.

Traditional urban planning often involves fragmented datasets and limited visualisation, making it difficult to evaluate the long-term impact of development decisions.

CIVITAS aims to bridge this gap through data-driven urban analysis, spatial intelligence, and interactive city planning.

## 💡 Our Solution

CIVITAS combines geospatial analysis, environmental assessment, urban intelligence, and 3D simulation into one platform.

It supports two major planning approaches:

- **Existing City Regeneration:** Analyse existing cities and compare their current conditions with proposed sustainable redevelopment plans.
- **New City Planning:** Evaluate potential development areas and support sustainable greenfield city planning.

## ✨ Key Features

### 1. Geospatial Intelligence
- Analyse satellite imagery and geographical datasets.
- Study land use, vegetation, built-up areas, and infrastructure.
- Identify environmental and urban development challenges.

### 2. Environmental Analysis
- Vegetation and green-cover assessment.
- Land surface temperature and heat-risk analysis.
- Built-up density analysis.
- Identification of environmentally sensitive areas.

### 3. Land Suitability Assessment
- Evaluate potential development zones.
- Assess environmental constraints.
- Analyse infrastructure and road accessibility.
- Identify suitable areas for future development.

### 4. Urban Risk Scoring
- Identify heat-prone areas.
- Highlight low-vegetation zones.
- Detect high-density regions.
- Identify infrastructure accessibility concerns.
- Generate colour-coded spatial risk indicators.

### 5. Intelligent Planning Recommendations
Generate data-driven recommendations for:
- Increasing green spaces.
- Improving road connectivity.
- Optimising land utilisation.
- Developing public facilities.
- Promoting sustainable urban growth.

### 6. Interactive 2D & 3D City Simulation
- Explore geographical areas through interactive maps.
- Zoom, rotate, and navigate city models.
- Visualise spatial risk and opportunity overlays.
- Compare existing and proposed city layouts.

### 7. Scenario Comparison
Evaluate changes between existing and proposed development scenarios using environmental, infrastructure, and land-use indicators.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Backend | Python, FastAPI |
| Geospatial Processing | GeoPandas, Rasterio, Shapely |
| Numerical Analysis | NumPy |
| Mapping | MapLibre / Leaflet |
| 3D Visualisation | CesiumJS / Three.js |
| Database | SQLite / PostgreSQL with PostGIS |
| Geospatial Data | GeoJSON, GeoTIFF |
| Data Sources | ISRO Bhuvan, ESA WorldCover, Copernicus, USGS Landsat, OpenStreetMap |

*The final technology list should reflect the libraries and services actually implemented in the project.*

## 🏗️ System Architecture

CIVITAS follows a modular architecture:

1. **Data Acquisition:** Collect geographical, satellite, environmental, and infrastructure datasets.
2. **Data Processing:** Clean, transform, and integrate spatial datasets.
3. **Urban Intelligence:** Perform environmental analysis, risk assessment, and land suitability calculations.
4. **Backend & Database:** Store processed results and expose them through APIs.
5. **Visualisation:** Display interactive maps, 3D city models, and analytical overlays.
6. **User Interface:** Allow users to explore, compare, and evaluate planning scenarios.

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git

### Backend Setup

```bash
git clone <repository-url>
cd CIVITAS

python -m venv .venv
```

Activate the virtual environment:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn civitas.api:app --reload --port 8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite.

*Note: Update these commands and directory paths to match the final repository structure.*

## 📊 Data Sources

CIVITAS is designed to use real-world geospatial datasets from sources such as:

- [ISRO Bhuvan](https://bhuvan.nrsc.gov.in/)
- [ESA WorldCover](https://esa-worldcover.org/)
- [Copernicus Data Space](https://dataspace.copernicus.eu/)
- [USGS Landsat](https://www.usgs.gov/landsat-missions)
- [OpenStreetMap](https://www.openstreetmap.org/)

Data attribution, licensing, acquisition dates, spatial resolution, and processing methods should be documented for every dataset used.

## 👥 Team Contributions

CIVITAS is developed collaboratively through three major modules:

| Member | Responsibility |
|---|---|
| Member 1 | Geospatial data processing, urban intelligence, risk assessment, recommendation engine, database, and backend |
| Member 2 | Interactive maps, 3D city simulation, spatial overlays, and scenario visualisation |
| Member 3 | Frontend development, dashboard, user interface, and module integration |

## 🎯 Vision

Our vision is to make urban planning more intelligent, accessible, sustainable, and data-driven by connecting geographical intelligence with interactive architectural simulation.

CIVITAS aims to support better planning decisions and help create cities that are environmentally responsible, infrastructure-efficient, and people-centric.

---

**CIVITAS – Building Better Places for People.**
