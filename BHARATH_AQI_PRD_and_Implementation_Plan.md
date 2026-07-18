# BHARATH AQI
## Product Requirements Document (PRD) & Complete Implementation Plan

**Version:** 1.0
**Date:** July 2026
**Project Type:** AI-Driven Air Quality Monitoring & Forecasting System for India

---

## 1. Executive Summary

BHARATH AQI is an intelligent, machine-learning-powered platform that monitors real-time air quality across India, forecasts future AQI trends, issues early pollution warnings, and delivers personalized health recommendations. The system aggregates data from government monitoring stations, satellite sources, and weather APIs, applies ML forecasting models, and presents insights through a web/mobile interface designed for citizens, health-sensitive groups, policymakers, and researchers.

---

## 2. Problem Statement

India faces a severe and growing air pollution crisis:

- Most existing AQI apps show **only real-time or historical data** — they lack reliable **short- and medium-term forecasting**.
- Citizens (especially asthma patients, children, elderly, outdoor workers) have **no personalized, actionable guidance** based on their health profile and location.
- Warnings are often issued **too late** for people to take preventive action (e.g., avoiding outdoor exercise, wearing masks, closing windows).
- Government monitoring stations (CPCB) are **sparse**, leaving many areas without hyperlocal estimates.
- There is no single **unified, India-specific** platform combining monitoring + forecasting + health recommendations + alerts in one intelligent system.

---

## 3. Goals & Objectives

| # | Goal | Success Criteria |
|---|------|-------------------|
| 1 | Real-time AQI monitoring across India | Data refreshed every 15–60 min, covering 200+ cities |
| 2 | Accurate AQI forecasting (24h, 72h, 7-day) | MAE < 15–20 AQI points on 24h forecast |
| 3 | Early pollution warning system | Alerts issued 6–24 hrs before threshold breach |
| 4 | Personalized health recommendations | Tailored to age, health conditions, activity type |
| 5 | Public accessibility | Web + mobile app, multilingual (Hindi/English + regional) |
| 6 | Scalability | Architecture supports pan-India expansion & new pollutant types |

---

## 4. Target Users / Personas

1. **General Citizens** — want daily AQI + simple "should I go outside" guidance.
2. **Health-Sensitive Individuals** (asthma, COPD, cardiac patients, pregnant women, elderly, children) — need personalized, stricter alerts.
3. **Outdoor Workers / Athletes / Schools** — need activity-timing recommendations.
4. **Urban Planners / Government Bodies** — need trend analytics, hotspot identification, and policy-support dashboards.
5. **Researchers / NGOs** — need historical datasets, API access, and downloadable reports.

---

## 5. Scope

### In Scope (Phase 1–3)
- Real-time AQI data ingestion (CPCB, OpenAQ, satellite-derived estimates, weather data)
- ML-based AQI forecasting (24h/72h/7-day)
- Health-based personalized recommendations
- Push/SMS/email pollution alerts
- Web dashboard + mobile app
- City/locality-level AQI maps with heatmaps
- Historical trend analysis & reports

### Out of Scope (Future Phases)
- Hardware IoT sensor manufacturing (may integrate 3rd-party low-cost sensors later)
- Indoor air quality monitoring
- Carbon credit / emissions trading features
- International expansion beyond India (initially)

---

## 6. Functional Requirements

### 6.1 Data Ingestion Module
- FR1: Fetch real-time AQI data from CPCB CCTNS/API, OpenAQ, IQAir, and satellite sources (Sentinel-5P, MODIS AOD).
- FR2: Ingest meteorological data (temperature, humidity, wind speed/direction, precipitation) from IMD/OpenWeather.
- FR3: Handle missing/sparse station data via spatial interpolation (Kriging/IDW) for hyperlocal estimates.
- FR4: Store raw + cleaned data in a time-series database.

### 6.2 Forecasting Engine
- FR5: Predict AQI for next 24h, 72h, and 7 days per city/locality.
- FR6: Support pollutant-level forecasting (PM2.5, PM10, NO2, SO2, CO, O3).
- FR7: Auto-retrain models periodically with new data (drift detection).
- FR8: Provide confidence intervals with each forecast.

### 6.3 Alerting & Early Warning System
- FR9: Define configurable AQI thresholds (Good/Moderate/Poor/Severe/Hazardous — per Indian National AQI standard).
- FR10: Trigger alerts (push notification, SMS, email) when forecast crosses threshold for user's location.
- FR11: Escalation logic for "Severe"/"Hazardous" categories (broader public alerts, possibly integrating with government disaster alert systems).

### 6.4 Personalized Health Recommendations
- FR12: Collect optional user health profile (age group, respiratory/cardiac conditions, pregnancy, outdoor activity level).
- FR13: Generate tailored guidance (e.g., "Avoid outdoor exercise between 7–10 AM", "Wear N95 mask", "Keep windows closed").
- FR14: Provide general public health tips sourced from WHO/CPCB guidelines.

### 6.5 User Interface (Web + Mobile)
- FR15: Real-time AQI dashboard with map view (color-coded by category).
- FR16: Forecast graphs (line charts with confidence bands).
- FR17: City/locality search and "current location" detection.
- FR18: Historical trend viewer (daily/weekly/monthly/yearly).
- FR19: Multilingual support (Hindi, English, + top regional languages).
- FR20: Downloadable reports (PDF/CSV) for researchers and institutions.

### 6.6 Admin & Analytics Module
- FR21: Admin dashboard for data quality monitoring, model performance tracking, and alert management.
- FR22: Analytics for policymakers — pollution hotspot identification, seasonal trend analysis.

---

## 7. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | API response time < 500ms for dashboard queries |
| Scalability | Support 1M+ concurrent users, 200+ cities, expandable to 1000+ localities |
| Availability | 99.5% uptime SLA |
| Data Freshness | Real-time data lag < 30 minutes |
| Security | Encrypted data at rest/transit, GDPR/India DPDP Act-compliant user data handling |
| Accessibility | WCAG 2.1 AA compliance for web/mobile UI |
| Localization | Multilingual UI, region-specific units/formats |
| Model Accuracy | MAE < 20 AQI points (24h), degrading gracefully for longer horizons |

---

## 8. System Architecture (High-Level)

```
                        ┌─────────────────────────┐
                        │   External Data Sources │
                        │ CPCB | OpenAQ | Satellite│
                        │ IMD/Weather APIs         │
                        └───────────┬─────────────┘
                                    │
                        ┌───────────▼─────────────┐
                        │   Data Ingestion Layer   │
                        │ (Airflow / Kafka streams)│
                        └───────────┬─────────────┘
                                    │
                    ┌───────────────▼────────────────┐
                    │   Data Lake / Warehouse         │
                    │ (Raw + Cleaned Time-Series Data)│
                    │  TimescaleDB / BigQuery         │
                    └───────────────┬────────────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
   ┌──────────▼─────────┐ ┌─────────▼──────────┐ ┌────────▼─────────┐
   │  ML Forecasting     │ │ Spatial Interpolation│ │ Alert Rule Engine│
   │ (LSTM/Transformer/  │ │ (Kriging/IDW model)  │ │ (threshold logic)│
   │  XGBoost ensemble)  │ │                      │ │                  │
   └──────────┬─────────┘ └─────────┬──────────┘ └────────┬─────────┘
              │                     │                     │
              └─────────────────────┼─────────────────────┘
                                    │
                        ┌───────────▼─────────────┐
                        │      Backend API Layer   │
                        │  (FastAPI / Node.js)     │
                        └───────────┬─────────────┘
                                    │
                ┌───────────────────┼───────────────────┐
                │                   │                   │
      ┌─────────▼────────┐ ┌────────▼────────┐ ┌────────▼─────────┐
      │  Web Dashboard    │ │  Mobile App     │ │ Notification Svc  │
      │ (React/Next.js)   │ │ (React Native)  │ │ (SMS/Push/Email)  │
      └───────────────────┘ └─────────────────┘ └───────────────────┘
```

---

## 9. Data Sources

| Source | Data Type | Access |
|--------|-----------|--------|
| CPCB (Central Pollution Control Board) | Ground station AQI, pollutant concentrations | Public API/CCR portal |
| OpenAQ | Aggregated global + India air quality data | Free API |
| Sentinel-5P (Copernicus) / MODIS | Satellite-derived Aerosol Optical Depth (AOD) | Free (ESA/NASA) |
| IMD / OpenWeatherMap | Meteorological data (wind, temp, humidity, rainfall) | API (free/paid tiers) |
| SAFAR (System of Air Quality Forecasting) | Existing India forecasting reference data | Public |
| Crowdsourced low-cost sensors (future) | Hyperlocal readings | Partnerships |

---

## 10. Machine Learning Approach

### 10.1 Problem Framing
Multi-horizon time-series forecasting per location, per pollutant, with exogenous weather features.

### 10.2 Feature Engineering
- Historical pollutant concentrations (lag features: 1h, 6h, 24h, 7-day rolling averages)
- Weather variables (temperature, humidity, wind speed/direction, precipitation, boundary layer height)
- Temporal features (hour, day-of-week, festival/stubble-burning season flags, holidays)
- Spatial features (distance to industrial zones, traffic density, population density)
- Satellite AOD values for spatial gap-filling

### 10.3 Model Candidates (Ensemble Approach)
| Model | Use Case |
|-------|----------|
| LSTM / GRU | Sequential short-term forecasting (24–72h) |
| Temporal Fusion Transformer (TFT) | Multi-horizon forecasting with interpretability |
| XGBoost / LightGBM | Baseline + feature-importance-driven tabular forecasting |
| Prophet / SARIMA | Seasonal trend decomposition, baseline comparison |
| Spatial Kriging / Graph Neural Networks | Filling gaps between sparse monitoring stations |

**Recommended approach:** Start with XGBoost/LightGBM as baseline (fast to ship), then introduce LSTM/TFT ensemble for improved multi-horizon accuracy once sufficient historical data is collected.

### 10.4 Model Evaluation Metrics
- MAE, RMSE per pollutant/horizon
- Category-accuracy (does forecast correctly predict AQI category: Good/Moderate/Poor/Severe)
- Alert precision/recall (false alarm rate for early warnings)

### 10.5 MLOps
- Model versioning (MLflow)
- Scheduled retraining pipeline (weekly/monthly)
- Drift detection (data + concept drift monitoring)
- A/B testing framework for model updates

---

## 11. Personalized Health Recommendation Engine

Rule-based + ML-assisted hybrid system:

- **Input:** forecasted AQI/pollutant levels, user health profile, planned activity, location
- **Logic:** Map AQI category + pollutant type + user sensitivity → recommendation templates (sourced from WHO/CPCB/NAAQS guidelines)
- **Output examples:**
  - "PM2.5 levels will be Severe from 6–9 AM tomorrow. As someone with asthma, avoid outdoor activity and keep rescue inhaler accessible."
  - "Good air quality expected today — ideal time for outdoor exercise between 5–7 PM."
- **Future enhancement:** Reinforcement-learning-based personalization using user feedback (did they follow the advice, did symptoms occur).

---

## 12. Technology Stack

| Layer | Technology |
|-------|-----------|
| Data Ingestion | Apache Airflow, Kafka |
| Storage | TimescaleDB (time-series), PostgreSQL (relational), Google BigQuery/S3 (data lake) |
| ML/Forecasting | Python, PyTorch/TensorFlow, XGBoost, scikit-learn, MLflow |
| Backend API | FastAPI (Python) or Node.js/Express |
| Frontend Web | React.js / Next.js, Tailwind CSS, Mapbox/Leaflet for maps |
| Mobile App | React Native / Flutter |
| Notifications | Firebase Cloud Messaging (push), Twilio (SMS), SendGrid (email) |
| Infrastructure | Docker, Kubernetes, AWS/GCP/Azure |
| Monitoring | Grafana, Prometheus |
| CI/CD | GitHub Actions / GitLab CI |
| Auth | OAuth2 / Firebase Auth |

---

## 13. Implementation Plan (Phased Roadmap)

### Phase 0 — Discovery & Planning (Weeks 1–3)
- Finalize requirements, data source agreements (CPCB API access, satellite data licensing)
- Define AQI calculation standard (India National AQI formula per CPCB)
- Set up cloud infrastructure & repos
- Team onboarding

### Phase 1 — Data Pipeline & MVP Dashboard (Weeks 4–9)
- Build data ingestion pipelines (CPCB, OpenAQ, weather APIs)
- Set up time-series database and data cleaning/validation logic
- Implement spatial interpolation for gap-filling
- Build MVP web dashboard: real-time AQI map + city search
- Deliverable: Live AQI monitoring for top 50 Indian cities

### Phase 2 — Forecasting Engine (Weeks 10–16)
- Feature engineering pipeline
- Train baseline models (XGBoost/LightGBM) for 24h forecasts
- Model evaluation & selection
- Integrate forecasts into dashboard (graphs with confidence bands)
- Deliverable: 24h AQI forecast live for pilot cities

### Phase 3 — Alerts & Personalization (Weeks 17–22)
- Build alert rule engine + notification services (push/SMS/email)
- User profile & health preference system
- Personalized recommendation engine (rule-based v1)
- Deliverable: Early warning system + personalized alerts

### Phase 4 — Mobile App & Multi-Horizon Forecasting (Weeks 23–30)
- Develop React Native/Flutter mobile app
- Extend forecasting to 72h and 7-day horizons using LSTM/TFT ensemble
- Multilingual support (Hindi + regional languages)
- Deliverable: Full mobile app + extended forecasts

### Phase 5 — Scale, Analytics & Public Launch (Weeks 31–36)
- Expand coverage to 200+ cities and hyperlocal estimates
- Admin/policy analytics dashboard (hotspot detection, trend reports)
- Load testing, security audit, accessibility compliance
- Public launch + marketing rollout

### Phase 6 — Post-Launch (Ongoing)
- Continuous model retraining & monitoring
- User feedback loop for recommendation engine improvement
- API access for researchers/government (data-as-a-service)
- Explore IoT/low-cost sensor partnerships for hyperlocal density

---

## 14. Team Structure (Recommended)

| Role | Responsibility |
|------|----------------|
| Product Manager | Requirements, roadmap, stakeholder coordination |
| Data Engineers (2) | Ingestion pipelines, data warehouse, ETL |
| ML Engineers/Data Scientists (2–3) | Forecasting models, feature engineering, MLOps |
| Backend Engineers (2) | API development, alert engine |
| Frontend/Mobile Engineers (2–3) | Web dashboard, mobile app |
| DevOps Engineer (1) | Infrastructure, CI/CD, monitoring |
| UI/UX Designer (1) | Dashboard & app design |
| Domain Expert (Environmental Science) | AQI standards validation, health guideline sourcing |
| QA Engineer (1) | Testing, accessibility, performance validation |

---

## 15. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Sparse/incomplete CPCB station data | Inaccurate hyperlocal estimates | Use satellite AOD + spatial interpolation to fill gaps |
| Model accuracy degradation during extreme events (stubble burning, Diwali) | Poor forecasts during high-impact periods | Add seasonal/event-based features, retrain more frequently around known events |
| API rate limits / data licensing restrictions | Data pipeline disruption | Negotiate access agreements early, build caching layers |
| False alarms in alert system | User trust erosion | Tune thresholds using precision/recall optimization, allow user-configurable sensitivity |
| Low user adoption | Limited impact | Partner with schools, RWAs, government health programs for distribution |
| Regulatory/data privacy compliance | Legal risk | Follow India's DPDP Act 2023, minimize PII collection, get explicit consent for health data |

---

## 16. Success Metrics (KPIs)

- **Forecast Accuracy:** MAE < 20 AQI points (24h horizon)
- **Alert Precision:** > 85% (minimize false alarms)
- **User Engagement:** DAU/MAU ratio, notification open rate
- **Coverage:** Number of cities/localities with live + forecasted AQI
- **Health Impact (long-term):** Self-reported reduction in outdoor exposure during high-pollution alerts (via user surveys)
- **System Reliability:** 99.5% uptime, data freshness < 30 min

---

## 17. Future Enhancements (Post Phase 6)

- Integration with wearables (real-time personal exposure tracking)
- AI chatbot for conversational AQI queries ("Is it safe to jog in Lodhi Garden right now?")
- Policy simulation tools (predict AQI impact of proposed interventions, e.g., odd-even scheme)
- Crowdsourced low-cost sensor network for hyperlocal density
- Integration with school/office HR systems for automated outdoor-activity advisories
- Carbon/pollution source attribution using satellite + traffic data fusion

---

## 18. Summary

BHARATH AQI combines robust data engineering, ensemble ML forecasting, and human-centered personalization to close the gap between raw pollution data and actionable public health guidance. The phased roadmap (roughly 8–9 months to full public launch) balances a fast MVP (real-time monitoring) with progressively more sophisticated forecasting and personalization capabilities, ensuring value delivery at every stage rather than a single big-bang release.
