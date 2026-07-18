# 🌬️ Bharath AQI — AI-Driven Air Quality Monitoring & Forecasting

Bharath AQI is a full-stack, machine-learning-ready platform that monitors real-time air quality in India, forecasts trends, and offers personalized, health-saving guidance based on user profiles.

This MVP is **Delhi-focused**, showcasing a rich dashboard, live stations map, pollutant breakdown, interactive health recommendation filters, and JWT-based authentication.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 14 (App Router) + TypeScript + Vanilla CSS + Leaflet (Maps) + ApexCharts (Visualizations)
- **Backend:** FastAPI (Python 3.12) + SQLAlchemy + TimescaleDB / PostgreSQL
- **Auth:** Custom JWT-based user authentication (signup, login, profile matching)
- **Data Source:** OpenAQ v3 API (CPCB station data) + data.gov.in (fallback)

---

## 📂 Project Structure

```
├── backend/                  # FastAPI Backend
│   ├── app/
│   │   ├── config.py         # Config & Pydantic Settings
│   │   ├── database.py       # SQLAlchemy & TimescaleDB setup
│   │   ├── models/           # User, AQI tables
│   │   ├── routers/          # API endpoint routers (AQI, Auth)
│   │   └── services/         # AQI CPCB calculator, OpenAQ API, Health advisories
│   ├── .env.example          # Template for credentials
│   ├── main.py               # Backend entrypoint
│   └── requirements.txt      # Python dependencies
│
└── frontend/                 # Next.js Frontend
    ├── src/
    │   ├── app/              # App router (Landing, Dashboard, Login, Signup)
    │   ├── components/       # Layouts, Custom Gauges, Charts, Maps
    │   └── lib/              # API client, TypeScript type interfaces
    └── package.json
```

---

## 🚀 Setup & Execution

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment variables:
   - Copy `.env.example` to `.env`
   - Fill in your database URI (e.g. Supabase, Railway, or local PostgreSQL)
   - Add your **OpenAQ API Key** (you can register for free at [api.openaq.org](https://api.openaq.org/register))
5. Launch the backend:
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   - API Docs will be available at: http://localhost:8000/api/docs

---

### 2. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   - Open http://localhost:3000 to view the application in your browser.

---

## 🫁 Key Features Implemented

1. **CPCB Sub-Index Calculator Engine:** Complies with the official Indian National Air Quality Index calculation rules for PM2.5, PM10, NO2, SO2, CO, O3, and NH3.
2. **Interactive Stations Map:** Live Leaflet-based map plotting individual monitoring stations in Delhi with color-coded markers.
3. **Personalized Health Advisories:** Toggle filters (Asthma, Pregnancy, Cardiac, Child/Elderly) to instantly see customized guidelines sourced from WHO and AIIMS protocols.
4. **24-Hour Trend Visualizations:** Interactive area chart showing the past 24 hours of AQI history with threshold lines.
