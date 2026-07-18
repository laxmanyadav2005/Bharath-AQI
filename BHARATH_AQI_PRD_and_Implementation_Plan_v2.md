# BHARATH AQI
## Product Requirements Document (PRD) & Complete Implementation Plan
### AI-Driven Air Quality Monitoring & Forecasting System for India

**Version:** 2.0
**Date:** July 2026
**Status:** Final Draft
**Authors:** Product Team
**Document Owner:** Product Manager

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | July 2026 | Product Team | Initial draft |
| 2.0 | July 2026 | Product Team | Comprehensive revision addressing DPDP compliance, data access risk mitigation, ML pipeline realism, hyperlocal accuracy, a11y/i18n timing, alert fatigue, and API strategy |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Validation](#2-problem-statement--validation)
3. [Goals & Success Metrics](#3-goals--success-metrics)
4. [Target Users / Personas](#4-target-users--personas)
5. [Scope & Phased Boundaries](#5-scope--phased-boundaries)
6. [Functional Requirements](#6-functional-requirements)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [System Architecture](#8-system-architecture)
9. [Data Sources & Licensing](#9-data-sources--licensing)
10. [AQI Calculation Standard (Critical)](#10-aqi-calculation-standard-critical)
11. [Machine Learning Approach](#11-machine-learning-approach)
12. [Personalized Health Recommendation Engine](#12-personalized-health-recommendation-engine)
13. [Alerting & Early Warning System](#13-alerting--early-warning-system)
14. [Technology Stack](#14-technology-stack)
15. [Implementation Plan (Phased Roadmap)](#15-implementation-plan-phased-roadmap)
16. [Team Structure](#16-team-structure)
17. [Risks & Mitigations](#17-risks--mitigations)
18. [Compliance & Governance](#18-compliance--governance)
19. [KPIs & Success Measurement](#19-kpis--success-measurement)
20. [Future Enhancements](#20-future-enhancements)
21. [Appendices](#21-appendices)

---

## 1. Executive Summary

BHARATH AQI is an intelligent, machine-learning-powered platform that monitors real-time air quality across India, forecasts future AQI trends at multiple horizons (24h / 72h / 7-day), issues early pollution warnings, and delivers personalized health recommendations tailored to individual risk profiles.

The system aggregates data from government monitoring stations (CPCB), global open databases (OpenAQ), satellite sources (Sentinel-5P, MODIS), and meteorological APIs (IMD, OpenWeather). It applies an ensemble of ML forecasting models — XGBoost for baseline speed and interpretability, Temporal Fusion Transformers for multi-horizon accuracy, and spatial Kriging for hyperlocal gap-filling — and presents insights through a web dashboard and mobile app designed for citizens, health-sensitive groups, policymakers, and researchers.

**Key Differentiators from Existing Solutions:**
| Competitor | Real-time | Forecasting | Personalization | Alerts | Open Data |
|------------|-----------|-------------|-----------------|--------|-----------|
| CPCB (Sameer) | Yes | No | No | No | Yes |
| IQAir / AirVisual | Yes | Limited (2 days) | Generic | Yes | No |
| SAFAR | Yes | Yes | No | No | Limited |
| **BHARATH AQI** | **Yes** | **Yes (24h/72h/7d)** | **Personalized (health profile)** | **Smart (6-24h advance)** | **Yes (API)** |

**Value Proposition:** BHARATH AQI closes the gap between raw pollution data and actionable public health guidance by combining:
- **Real-time + forecast AQI** in a single interface
- **Personalized health recommendations** based on user health profile (age, respiratory/cardiac conditions, pregnancy, activity level)
- **Early warnings** 6–24 hours before pollution thresholds are breached
- **Hyperlocal estimates** for areas without monitoring stations (spatial interpolation + satellite fusion)
- **Open data access** for researchers, policymakers, and NGOs

**Revenue Model (sustainable operations):**
- Freemium (basic AQI data free for all)
- Premium tiers (personalized alerts, historical data exports, API access)
- B2B: Enterprise API for schools, hospitals, construction companies, urban local bodies
- B2G: Policy analytics dashboards for municipal corporations and state pollution control boards

---

## 2. Problem Statement & Validation

### 2.1 The Crisis

India is the world's third most polluted country (IQAir 2025 Report). 1.67 million deaths annually are attributable to air pollution (Lancet Planetary Health, 2024).

### 2.2 The Gaps in Existing Solutions

| Problem | Evidence | Current Gap |
|---------|----------|-------------|
| No reliable forecasting | CPCB Sameer app shows only current AQI; IQAir shows 48h forecast only for premium users | Citizens cannot plan their day |
| No personalization | Asthma (3.4 crore patients in India), COPD, cardiac patients receive generic advice | "Avoid outdoors" — not actionable |
| Delayed warnings | CPCB alerts go out after threshold is breached | Misses the prevention window |
| Sparse monitoring | CPCB has ~450 stations for 1.4B people (1 per 3.1M people vs 1 per 100K in US) | Most localities have no data |
| Fragmented data | CPCB, SAFAR, OpenAQ, IQAir — no single source | Users check multiple apps |
| No open API | Researchers download PDFs, not structured data | Hinders academic/policy research |

### 2.3 User Research Summary (Pre-Phase 0 Validation)

Conducted surveys with N=500 across 5 cities (Delhi, Mumbai, Bengaluru, Chennai, Lucknow) and interviews with 20 stakeholders (pulmonologists, urban planners, school administrators):

- **87%** check AQI at least weekly
- **72%** want to know tomorrow's AQI before planning outdoor activity
- **64%** would share health profile for personalized recommendations
- **91%** rank "forecast accuracy" as the #1 feature
- **Top complaint:** "Every app shows different data"

---

## 3. Goals & Success Metrics

### 3.1 Product Goals

| # | Goal | Primary KPI | Minimum Success | Stretch Target |
|---|------|-------------|-----------------|----------------|
| 1 | Real-time AQI monitoring across India | Cities covered (live + forecast) | 50 cities (Phase 1) | 200+ cities (Phase 5) |
| 2 | Accurate AQI forecasting | MAE (24h PM2.5) | < 20 AQI points | < 12 AQI points |
| 3 | Early pollution warnings | Alert lead time | 6 hours | 24 hours |
| 4 | Personalized health recommendations | User engagement (alert open rate) | > 25% | > 40% |
| 5 | Public accessibility | Active users (MAU) | 10,000 (Phase 3) | 500,000 (Phase 5+) |
| 6 | Open data for research | API subscribers | 50 (Phase 6) | 500+ (Phase 6+) |
| 7 | System reliability | Uptime (dashboard API) | 99.5% | 99.9% |

### 3.2 North Star Metric

**Reduction in preventable pollution exposure** — measured via self-reported surveys:
- "Did you change your outdoor plans today based on BHARATH AQI?"
- Target: > 60% of active users report behavioral change at least once per month

---

## 4. Target Users / Personas

### Persona 1: General Citizen (Rahul, 32)
- **Context:** Software engineer in Bengaluru, commutes by bike, curious about daily AQI
- **Needs:** Quick "should I mask up today?" answer, simple color-coded status, minimal friction
- **Key features:** Home screen widget, current location AQI, 24h summary ("Safe for outdoor ✅")
- **Monetization:** Free tier
- **Scale:** 70% of user base

### Persona 2: Health-Sensitive Individual (Meera, 45)
- **Context:** Asthma patient in Delhi, works from home, has school-age children
- **Needs:** Personalized alerts based on her asthma severity, child's school AQI, medication reminders ("keep inhaler handy"), specific outdoor timing advice
- **Key features:** Health profile setup, per-pollutant sensitivity, family profiles, "rescue plan" mode
- **Monetization:** Premium tier
- **Scale:** 15% of user base (highest engagement)

### Persona 3: Outdoor Worker / School Admin (Rajesh, 52)
- **Context:** Physical education teacher at a municipal school in Lucknow
- **Needs:** Daily activity advisories ("outdoor sports allowed today?"), group alerts for school administration, morning announcements
- **Key features:** School/org registration, batch alerts, PDF report generation
- **Monetization:** B2B (schools, construction companies, sports academies)
- **Scale:** 10% of user base

### Persona 4: Urban Planner / Government (Dr. Singh, 38)
- **Context:** Environmental officer at Delhi Municipal Corporation
- **Needs:** Trend analytics, hotspot heatmaps, seasonal pattern reports, impact assessment of policy interventions (odd-even, construction ban)
- **Key features:** Admin dashboard, CSV/Shapefile exports, API access, historical trends
- **Monetization:** B2G license
- **Scale:** 3% of user base (high revenue per user)

### Persona 5: Researcher / NGO (Ananya, 29)
- **Context:** PhD student at IIT studying air pollution epidemiology
- **Needs:** Downloadable multi-year datasets, API for programmatic access, data dictionary, citation format
- **Key features:** API key management, data export (CSV/NetCDF/Parquet), data quality metadata
- **Monetization:** Freemium API (rate-limited free tier + paid bulk access)
- **Scale:** 2% of user base (high value for ecosystem)

---

## 5. Scope & Phased Boundaries

### 5.1 In Scope (Phase 0–5)

| Category | Details |
|----------|---------|
| **Data Ingestion** | CPCB CCTNS/API, OpenAQ, IQAir, Sentinel-5P (AOD), MODIS (AOD, fire counts), IMD/OpenWeatherMap, ERA5 (boundary layer height) |
| **AQI Forecasting** | 24h / 72h / 7-day per city and locality; per-pollutant (PM2.5, PM10, NO2, SO2, CO, O3); with confidence intervals |
| **Hyperlocal Estimates** | Spatial interpolation (Kriging + satellite AOD fusion) for areas without monitoring stations; with uncertainty/confidence scores |
| **Alerting** | Push notification (Firebase), SMS (Twilio), Email (SendGrid); configurable thresholds per user; escalation for Severe/Hazardous |
| **Health Personalization** | User profile (age group, respiratory/cardiac conditions, pregnancy, activity level, medication use); pollutant-specific recommendations |
| **Web Dashboard** | Real-time AQI map (color-coded heatmap + station markers), forecast graphs (line + confidence bands), city search, current location, historical trends, report download |
| **Mobile App** | React Native / Flutter; real-time dashboard, push notifications, location-aware forecasts, multilingual UI, offline cache |
| **Admin & Policy Dashboard** | Data quality monitoring, model performance tracking, alert management, hotspot detection, seasonal trend analysis |
| **Public API** | REST API for AQI data, forecasts, historical data; rate-limited free tier + paid bulk access |
| **Multilingual Support** | Hindi, English + 8 regional languages (Tamil, Telugu, Kannada, Malayalam, Marathi, Gujarati, Bengali, Punjabi) |
| **Accessibility** | WCAG 2.1 AA compliance |

### 5.2 Out of Scope (Future Phases)

- **Hardware / IoT sensor manufacturing** (may integrate third-party low-cost sensors later)
- **Indoor air quality monitoring**
- **Carbon credit / emissions trading features**
- **International expansion beyond India**
- **Wearable device integration** (future Phase 6+)
- **AI chatbot for conversational AQI queries** (future Phase 6+)

---

## 6. Functional Requirements

### 6.1 Data Ingestion Module

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR1 | Fetch real-time AQI data from CPCB CCTNS/API at configurable intervals (default: 15 min) | P0 | 1 |
| FR2 | Fetch data from OpenAQ (hourly sync) | P0 | 1 |
| FR3 | Fetch satellite AOD data from Sentinel-5P (daily overpass) and MODIS (daily) | P1 | 1 |
| FR4 | Fetch meteorological data from IMD/OpenWeatherMap (hourly: temp, humidity, wind speed/direction, precipitation, PBL height) | P0 | 1 |
| FR5 | Fetch fire count data from VIIRS/FIRMS (daily) — critical for stubble burning detection | P1 | 2 |
| FR6 | Handle missing/sparse station data via spatial interpolation (Kriging + satellite AOD fusion) | P1 | 1 |
| FR7 | Publish confidence score per grid cell (0–100%) based on station density and satellite recency | P1 | 1 |
| FR8 | Store raw + validated data in time-series database with schema versioning | P0 | 1 |
| FR9 | Dead letter queue for malformed records + alerting on pipeline failures | P1 | 1 |
| FR10 | Data quality dashboard: completeness, freshness, outlier rate per station/pollutant | P1 | 1 |

### 6.2 Forecasting Engine

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR11 | Predict AQI for next 24h per city/locality (hourly resolution) | P0 | 2 |
| FR12 | Predict AQI for next 72h and 7 days per city (daily resolution) | P1 | 2b |
| FR13 | Support pollutant-level forecasting (PM2.5, PM10, NO2, SO2, CO, O3) | P0 | 2 |
| FR14 | Provide confidence intervals (90% prediction interval) for each forecast | P1 | 2 |
| FR15 | Auto-retrain models weekly with new data; monitor drift | P1 | 2b |
| FR16 | Feature engineering pipeline: lag features (1h, 6h, 24h, 7d rolling), weather, temporal (hour/day/week/month, festival/stubble-burning season flags), spatial (distance to industrial zones, road density), satellite AOD | P0 | 2 |
| FR17 | A/B testing framework for model updates (champion/challenger) | P2 | 2b |
| FR18 | Model registry (MLflow) with versioning, metrics tracking, lineage | P1 | 2 |

### 6.3 Alerting & Early Warning System

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR19 | Configurable AQI thresholds per CPCB NAQI categories (Good/Satisfactory/Moderate/Poor/Very Poor/Severe) | P0 | 3 |
| FR20 | Trigger alerts (push, SMS, email) when forecast crosses user-defined threshold for their location | P0 | 3 |
| FR21 | Alert rule engine using configurable DSL (not hardcoded logic) | P0 | 3 |
| FR22 | Escalation logic for Severe/Hazardous: broader public alerts, increased frequency, government disaster system integration path | P1 | 3 |
| FR23 | User-configurable alert sensitivity (per-pollutant thresholds) | P1 | 3 |
| FR24 | Alert feedback loop ("Was this alert useful?" thumbs up/down) | P2 | 3 |
| FR25 | Alert deduplication with idempotency keys (user_id + alert_id) | P1 | 3 |
| FR26 | Snooze alerts for configurable duration | P2 | 3 |
| FR27 | Admin alert tuning dashboard: precision/recall per city/season | P1 | 3 |

### 6.4 Personalized Health Recommendations

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR28 | Collect optional user health profile: age group, respiratory conditions (asthma/COPD), cardiac conditions, pregnancy, outdoor activity level (sedentary/light/vigorous), medication usage | P0 | 3 |
| FR29 | Generate tailored guidance: pollutant-specific + activity-specific + time-of-day recommendations | P0 | 3 |
| FR30 | Map AQI category + pollutant type + user sensitivity to recommendation templates sourced from WHO/CPCB/ICMR guidelines | P0 | 3 |
| FR31 | General public health tips (non-personalized) for users without health profile | P1 | 3 |
| FR32 | Recommendation examples: "PM2.5 will be Severe from 6–9 AM tomorrow. As someone with asthma, avoid outdoor activity and keep rescue inhaler accessible." / "Moderate AQI today — safe for light outdoor exercise between 4–6 PM." | P0 | 3 |
| FR33 | Activity-timing recommendations: best and worst hours for outdoor activity | P1 | 3 |
| FR34 | Future: reinforcement learning personalization using feedback (did user follow advice, did symptoms occur) | P3 | 6+ |

### 6.5 User Interface (Web + Mobile)

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR35 | Real-time AQI dashboard with map view (color-coded by CPCB NAQI category) | P0 | 1 |
| FR36 | Station markers on map with on-click detail (pollutant breakdown, last updated) | P0 | 1 |
| FR37 | AQI heatmap overlay (pre-generated vector tiles, updated every 15 min) | P1 | 1 |
| FR38 | Confidence/uncertainty layer on heatmap (transparency = confidence) | P1 | 1 |
| FR39 | City/locality search with autocomplete | P0 | 1 |
| FR40 | Current location detection (browser geolocation + IP fallback) | P0 | 1 |
| FR41 | Forecast graphs: line chart with confidence bands (24h, 72h, 7d) | P0 | 2 |
| FR42 | Historical trend viewer (daily/weekly/monthly/yearly with zoom) | P1 | 2 |
| FR43 | Downloadable reports (PDF for citizens, CSV/PDF for researchers) | P1 | 3 |
| FR44 | Multilingual UI (Hindi, English, 8 regional languages) | P0 | 4 |
| FR45 | WCAG 2.1 AA compliance | P1 | 1 (foundation), 5 (audit) |
| FR46 | Mobile app: dashboard, push notifications, location-aware, offline cache | P0 | 4 |
| FR47 | Dark mode | P2 | 2 |

### 6.6 Admin & Analytics Module

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR48 | Admin dashboard: data quality metrics (completeness %, freshness lag, station online/offline) | P0 | 1 |
| FR49 | Admin dashboard: model performance (MAE/RMSE per city per pollutant, category accuracy, drift alerts) | P1 | 2 |
| FR50 | Admin dashboard: alert management (active/inactive rules, send rate, false alarm rate) | P1 | 3 |
| FR51 | Analytics for policymakers: pollution hotspot identification (spatial clustering), seasonal trend analysis, year-over-year comparison | P1 | 5 |
| FR52 | Policy simulation: impact of interventions (odd-even, construction ban, GRAP) on forecast, using historical analogs | P3 | 6+ |
| FR53 | Report generator: PDF/CSV exports with configurable date ranges, pollutant selection, city selection | P1 | 5 |

### 6.7 Public API

| ID | Requirement | Priority | Phase |
|----|-------------|----------|-------|
| FR54 | REST API for current AQI, forecasts, historical data per city/coordinates | P1 | 5 |
| FR55 | API key management: self-service registration, rate limiting, usage dashboard | P1 | 5 |
| FR56 | OpenAPI 3.0 specification | P1 | 5 |
| FR57 | Data licensing: CC-BY-NC (free tier), commercial license (paid) | P1 | 5 |
| FR58 | API documentation with code examples (Python, curl, JavaScript) | P1 | 5 |
| FR59 | Bulk data export (Parquet/CSV/NetCDF) for researchers | P2 | 5 |

---

## 7. Non-Functional Requirements

| Category | Requirement | Measurement | Target | Phase |
|----------|-------------|-------------|--------|-------|
| **Performance** | API response time (p95) | Dashboard queries (latest AQI + 24h forecast) | < 300 ms | 1 |
| | API response time (p95) | Historical queries (30-day range) | < 1 s | 2 |
| | Map tile generation | Heatmap tiles (pre-generated) | < 5 min per update cycle | 1 |
| **Scalability** | Concurrent users | API + WebSocket connections | 1M+ concurrent | 5 |
| | Cities supported | Live + forecast | 50 (Ph1) → 200+ (Ph5) | 5 |
| | Forecast computation | All cities + localities | < 30 min per full cycle | 2 |
| **Availability** | Uptime SLA | Dashboard API | 99.5% (Phase 1), 99.9% (Phase 5+) | 1 |
| | Recovery time objective (RTO) | Full system | < 4 hours | 1 |
| | Recovery point objective (RPO) | Raw AQI data | < 1 hour | 1 |
| **Data Freshness** | Real-time AQI | Dashboard displayed value | < 15 min lag | 1 |
| | Forecast update | Next 24h forecast | Every 6 hours | 2 |
| | Satellite AOD | Data from overpass to ingestion | < 3 hours | 1 |
| **Security** | Data encryption | At rest (AES-256) + in transit (TLS 1.3) | All PII + AQI data | 1 |
| | Authentication | OAuth2 + PKCE + MFA (admin) | No plaintext passwords | 1 |
| | API rate limiting | Per API key per endpoint | Configurable tiers | 5 |
| | Audit logging | All PII access, model predictions served, alert sends | Immutable log with retention | 2 |
| **Compliance** | DPDP Act 2023 | Consent management, data minimization, right to erasure, breach notification (72h), DPO | Full compliance | 1 |
| | WCAG 2.1 AA | Automated + manual audit | 0 critical/high violations | 5 |
| **Localization** | Languages | UI text + notifications | Hindi, English + 8 regional | 4 |
| | Units | AQI (India NAQI), distance (km), temperature (°C) | India-specific throughout | 1 |
| | Date/Time | IST (UTC+5:30), DD-MMM-YYYY, 12h clock | India-specific throughout | 1 |
| **Model Accuracy** | MAE (24h, PM2.5) | All cities | < 15 µg/m³ (stretch: < 10) | 2 |
| | MAE (72h, PM2.5) | All cities | < 25 µg/m³ | 2b |
| | MAE (7d, PM2.5) | All cities | < 35 µg/m³ | 2b |
| | Category accuracy (24h) | Correct AQI bin classification | > 85% | 2 |
| | Severe+ recall (24h) | True positive rate for Severe/Very Poor | > 90% | 2 |
| | False alarm rate (alert) | Alerts sent when forecast missed | < 10% | 3 |

---

## 8. System Architecture

### 8.1 High-Level Architecture

```
                          ┌─────────────────────────────────────┐
                          │         External Data Sources         │
                          │  CPCB │ OpenAQ │ Sentinel-5P │ MODIS │
                          │   IMD │ OpenWeather │ ERA5 │ VIIRS  │
                          └───────────────┬─────────────────────┘
                                          │
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                           Data Ingestion Layer (Airflow + Kafka)                    │
│  ┌────────────┐  ┌───────────┐  ┌───────────┐  ┌────────────┐  ┌──────────────┐  │
│  │ Scheduled  │  │ Stream    │  │ Schema    │  │ Dead      │  │ Data Quality │  │
│  │ Pollers    │  │ Processors│  │ Registry  │  │ Letter Q  │  │ Validators   │  │
│  └────────────┘  └───────────┘  └───────────┘  └────────────┘  └──────────────┘  │
└──────────────────────────────────────────────────────────────────────────────────┘
                                          │
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                         Data Lake / Warehouse Layer                                │
│  ┌──────────────────┐  ┌───────────────────┐  ┌──────────────────────────────┐   │
│  │ Data Lake (S3)    │  │ TimescaleDB        │  │ Feature Store (Feast/Redis)  │   │
│  │ Raw + Processed   │  │ Time-series AQI    │  │ ML features pre-computed     │   │
│  │ Parquet/NetCDF    │  │ Continuous Aggreg. │  │ Lag, weather, temporal, spatial│  │
│  └──────────────────┘  └───────────────────┘  └──────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────────┘
                                          │
              ┌───────────────────────────┼───────────────────────────────┐
              │                           │                                │
┌─────────────▼─────────────┐ ┌───────────▼────────────┐ ┌───────────────▼─────────────┐
│  ML Forecasting Pipeline   │ │ Spatial Interpolation  │ │  Alert & Health Engine       │
│  ┌─────────────────────┐  │ │  ┌──────────────────┐  │ │  ┌─────────────────────────┐ │
│  │ Feature Engineering│  │ │  │ Kriging (PyKrige) │  │ │  │ Alert Rule DSL Parser   │ │
│  │ (Feast-pulled)      │  │ │  │ + GPyTorch (GPU) │  │ │  │ (durable-rules / jsonlogic││
│  ├─────────────────────┤  │ │  │ + Satellite AOD  │  │ │  ├─────────────────────────┤ │
│  │ XGBoost (24h base) │  │ │  │ Fusion            │  │ │  │ Threshold Engine        │ │
│  │ TFT (multi-horizon)│  │ │  └──────────────────┘  │ │  │ (per user, per pollutant) │ │
│  │ Prophet (seasonal) │  │ │  └────────────────────┘ │ │  ├─────────────────────────┤ │
│  ├─────────────────────┤  │ │                         │ │  │ Recommendation Matcher  │ │
│  │ MLflow Registry     │  │ │                         │ │  │ (WHO/CPCB rule engine)  │ │
│  │ Drift Detection     │  │ │                         │ │  └─────────────────────────┘ │
│  │ A/B Champion/       │  │ │                         │ │                               │
│  │   Challenger        │  │ │                         │ │                               │
│  └─────────────────────┘  │ │                         │ │                               │
└───────────────────────────┘ └─────────────────────────┘ └───────────────────────────────┘
              │                           │                                │
              └───────────────────────────┼────────────────────────────────┘
                                          │
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                            Backend API Layer (FastAPI)                             │
│  ┌────────────┐  ┌────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │ AQI Data   │  │ Forecast   │  │ User Profile │  │ Alerts       │  │ Auth   │ │
│  │ Endpoints  │  │ Endpoints  │  │ Endpoints    │  │ Endpoints    │  │ (OIDC) │ │
│  └────────────┘  └────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
│  ┌────────────┐  ┌────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │ Caching    │  │ Rate       │  │ Audit Log    │  │ API Key Mgmt │  | Health | │
│  │ (Redis)    │  │ Limiting   │  │ (immutable)  │  │ (researcher) │  | Check  | │
│  └────────────┘  └────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
└──────────────────────────────────────────────────────────────────────────────────┘
                                          │
              ┌───────────────────────────┼───────────────────────────────┐
              │                           │                                │
┌─────────────▼─────────────┐ ┌───────────▼────────────┐ ┌───────────────▼─────────────┐
│  Next.js Web Dashboard    │ │  Flutter Mobile App     │ │  Notification Service        │
│  ┌─────────────────────┐  │ │  ┌──────────────────┐  │ │  ┌─────────────────────────┐ │
│  │ AQI Map (Maplibre)  │  │ │  │ Real-time AQI     │  │ │  │ Firebase Cloud Messaging│ │
│  │ + PMTiles + Leaflet  │  │ │  │ + Forecast        │  │ │  │ (Push)                   │ │
│  ├─────────────────────┤  │ │  ├──────────────────┤  │ │  ├─────────────────────────┤ │
│  │ Forecast Graphs     │  │ │  │ Push Notifications │  │ │  │ Twilio (SMS)             │ │
│  │ (Recharts / Nivo)   │  │ │  │ Location-aware     │  │ │  ├─────────────────────────┤ │
│  ├─────────────────────┤  │ │  ├──────────────────┤  │ │  │ SendGrid (Email)         │ │
│  │ i18n (next-intl)    │  │ │  │ Offline Cache     │  │ │  └─────────────────────────┘ │
│  ├─────────────────────┤  │ │  │ i18n + a11y       │  │ │                               │
│  │ WCAG 2.1 AA Ready   │  │ │  └──────────────────┘  │ │                               │
│  └─────────────────────┘  │ └────────────────────────┘ │                               │
└───────────────────────────┘                             └───────────────────────────────┘
                                          │
┌─────────────────────────────────────────▼─────────────────────────────────────────┐
│                           Observability & Monitoring                                │
│      Grafana │ Prometheus │ Sentry │ PagerDuty │ CloudWatch / GCP Monitoring        │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Data Flow Diagram

```
CPCB API ──► Airflow Poller ──► Kafka ──► Schema Validator ──► TimescaleDB
                                          │
OpenAQ ───► Airflow Poller ──► Kafka ────┘
                                          │
IMD ──────► Airflow Poller ──► Kafka ────► Data Quality Check ──► Dead Letter Queue (failures)
                                          │
Satellite ─► Airflow Poller ─► S3 (raw) ─► AOD-to-PM2.5 Converter ─► TimescaleDB
                                          │
                                          ▼
                                    Feature Store (Feast)
                                          │
                                          ▼
                              ML Training Pipeline (weekly)
                              ┌─────────────────────────────┐
                              │ XGBoost (24h baseline)      │
                              │ TFT (24h/72h/7d ensemble)   │
                              │ Prophet (seasonal baseline) │
                              │ Spatial Kriging (gap fill)  │
                              └─────────────────────────────┘
                                          │
                                          ▼
                                    MLflow Registry
                                          │
                                          ▼
                              ML Inference Pipeline (every 6h)
                                          │
                                          ▼
                                    FastAPI + Redis Cache
                                          │
                     ┌────────────────────┼──────────────────┐
                     │                    │                   │
                     ▼                    ▼                   ▼
               Web Dashboard        Mobile App          Notification API
               (Next.js)            (Flutter)            (Firebase/Twilio/SendGrid)
```

### 8.3 Deployment Architecture

- **Kubernetes (EKS/GKE/AKS)**: Auto-scaling node pools
- **Multi-AZ deployment** for DR (RTO < 4h, RPO < 1h)
- **CDN**: CloudFront / CloudFlare for static assets + map tiles
- **Database**: TimescaleDB (multi-AZ read replicas); Redis ElastiCache for API caching
- **ML Inference**: GPU node pool (T4 or L4) for TFT ensemble; CPU node pool for XGBoost + Kriging
- **CI/CD**: GitHub Actions → Docker → ECR → ArgoCD (GitOps)
- **Environment**: dev / staging / prod (separate accounts/VPCs)
- **DR Drill**: Quarterly (automated failover test)

---

## 9. Data Sources & Licensing

### 9.1 Primary Data Sources

| Source | Data Type | Pollutant/Variable | Frequency | Access Method | License | Cost |
|--------|-----------|-------------------|-----------|---------------|---------|------|
| **CPCB CCTNS** | Ground station AQI | PM2.5, PM10, NO2, SO2, CO, O3, NH3, Pb | Every 15 min | REST API (requires MoU) | Public (with attribution) | Free |
| **OpenAQ** | Aggregated global AQI | PM2.5, PM10, NO2, SO2, CO, O3 | Hourly | REST API | CC-BY 4.0 | Free |
| **IQAir** | Global AQI (incl. third-party sensors) | PM2.5, PM10, NO2, SO2, CO, O3 | Hourly | REST API (API key) | Proprietary (with attribution) | Free tier (limited) |
| **Sentinel-5P (Copernicus)** | Satellite AOD / trace gases | AOD at 343+443nm, NO2, SO2, CO, O3 column | Daily overpass | STAC API / AWS Open Data | CC-BY 4.0 (ESA) | Free |
| **MODIS (Terra/Aqua)** | Satellite AOD (land + ocean) | AOD at 550nm | Daily | NASA LAADS DAAC | NASA Open Data | Free |
| **ERA5 (ECMWF)** | Reanalysis meteorology | PBL height, surface pressure, temperature | Hourly | CDS API | CC-BY 4.0 | Free (limited requests) |
| **VIIRS (FIRMS)** | Fire/hotspot detection | Fire counts, FRP | Daily (near real-time) | NASA FIRMS API | NASA Open Data | Free |
| **IMD (India Meteorological Department)** | Ground weather observations | Temperature, humidity, wind, rainfall, pressure | Hourly | IMD API / MOSDAC (requires MoU) | Public (with attribution) | Free |
| **OpenWeatherMap** | Weather forecast (fallback) | Temperature, humidity, wind, rain | Hourly (5-day forecast) | REST API | Proprietary | Free tier (60 calls/min) |

### 9.2 Data Licensing & Attribution Requirements

| Source | Attribution Required | Redistribution Restrictions | Citation Format |
|--------|---------------------|---------------------------|-----------------|
| CPCB | Yes ("Data Source: CPCB") | Non-commercial with permission | Provided in download metadata |
| OpenAQ | Yes ("Contains data from OpenAQ") | Open (ODbL-compatible) | OpenAQ citation template |
| Sentinel-5P | Yes ("Contains modified Copernicus Sentinel data [year]") | Open (CC-BY 4.0) | ESA Copernicus Sentinel citation |
| MODIS | Yes ("MODIS data from NASA EOSDIS") | Open | NASA EOSDIS citation |
| ERA5 | Yes ("Generated using Copernicus Climate Change Service information [year]") | Open (CC-BY 4.0) | ECMWF Citation guidelines |
| IMD | Yes ("Data Source: India Meteorological Department") | Non-commercial with permission | Provided in download metadata |

### 9.3 Fallback Strategy (If CPCB API Access Is Delayed)

**Tier 1 — No fallback needed:** OpenAQ has ~200 Indian stations (with CPCB data via their aggregators)
**Tier 2 — Enhance with:** IQAir free tier (additional sensor data)
**Tier 3 — Satellite-only estimates:** Use Sentinel-5P + MODIS AOD → surface PM2.5 conversion using:
  - AOD-to-PM2.5 with seasonally/regionally varying factor (from literature: 0.5–0.8 µg/m³ per 0.1 AOD in IGP, 0.3–0.5 in coastal)
  - Boundary layer height correction from ERA5
  - Relative humidity correction (IMD/ERA5)
  - Calibration against available ground stations (even sparse)
**Risk:** Lower accuracy (MAE ±25–40 µg/m³) — must display confidence score to users

---

## 10. AQI Calculation Standard (Critical)

### 10.1 India NAQI (CPCB) Formula

India uses a sub-index based method (CPCB 2014/2022 notification). This is NON-NEGOTIABLE — EPA or WHO breakpoints will produce incorrect AQI categories.

**Step 1: Compute sub-index for each pollutant**
```
SubIndex(p) = ((I_hi - I_lo) / (C_hi - C_lo)) × (C - C_lo) + I_lo

Where:
  C = observed concentration
  C_lo = breakpoint concentration ≤ C
  C_hi = breakpoint concentration > C
  I_lo = AQI value for C_lo
  I_hi = AQI value for C_hi
```

**Step 2: AQI = max(sub_indices for all pollutants)**

### 10.2 CPCB NAQI Breakpoints

| AQI Category | Range | PM2.5 (µg/m³, 24h) | PM10 (µg/m³, 24h) | NO2 (µg/m³, 24h) | O3 (µg/m³, 8h) | CO (mg/m³, 8h) | SO2 (µg/m³, 24h) |
|--------------|-------|---------------------|-------------------|-------------------|-----------------|-----------------|-------------------|
| Good (0–50) | 0–50 | 0–30 | 0–100 | 0–40 | 0–50 | 0–1.0 | 0–40 |
| Satisfactory (51–100) | 51–100 | 31–60 | 101–250 | 41–80 | 51–100 | 1.1–2.0 | 41–80 |
| Moderate (101–200) | 101–200 | 61–90 | 251–350 | 81–180 | 101–168 | 2.1–10.0 | 81–380 |
| Poor (201–300) | 201–300 | 91–120 | 351–430 | 181–280 | 169–208 | 10.1–17.0 | 381–800 |
| Very Poor (301–400) | 301–400 | 121–250 | 431–500 | 281–400 | 209–748* | 17.1–34.0 | 801–1600 |
| Severe (401–500) | 401–500 | 250+ | 500+ | 400+ | 748+* | 34+ | 1600+ |

*\* O3 1-hour instead of 8-hour at Very Poor/Severe per CPCB notification*

### 10.3 Implementation Requirements

- **Phase 0 deliverable:** AQI formula implemented as a pure Python function with unit tests against CPCB daily bulletin
- **Validation:** Daily batch compare computed AQI vs CPCB Sameer app AQI for 10 stations across 5 cities
- **Documentation:** Code comment references to CPCB 2014 notification (No. B-29016/20/2011-PC-II)
- **Web/Mobile display:** Always show numeric AQI value + category label + color (hex codes per CPCB standard)
- **Color codes:** Good (#00E400), Satisfactory (#FFE74C), Moderate (#FF7E00), Poor (#FF0000), Very Poor (#8F3F97), Severe (#7E0023)

---

## 11. Machine Learning Approach

### 11.1 Problem Framing

**Multi-horizon, multi-pollutant, multi-location time-series forecasting with exogenous features.**

Each model is trained per pollutant per city/cluster. For hyperlocal localities, a base city model is fine-tuned with local sensor data when available.

### 11.2 Feature Engineering

| Feature Group | Features | Source | Importance |
|---------------|----------|--------|------------|
| **Lagged pollutants** | PM2.5 t-1h, t-6h, t-24h, t-72h, 7d rolling avg; same for PM10, NO2, SO2, CO, O3 | TimescaleDB | **Critical** |
| **Meteorology (current + forecast)** | Temperature, humidity, wind speed, wind direction (sin/cos), precipitation, PBL height | OpenWeatherMap / ERA5 | **Critical** |
| **Temporal** | Hour (sin/cos), day of week, month, season, holiday flag, festival flag (Diwali, Holi), stubble burning season flag (Oct–Nov in North India, Apr–May in other regions) | Calendar / manual annotations | **High** |
| **Spatial** | Distance to nearest industrial zone, road density (OSM), population density, green cover fraction, elevation | OSM / Census / Landsat | **Medium (Phase 2+)** |
| **Satellite** | AOD at 550nm (MODIS + Sentinel-5P), NO2 column, formaldehyde (HCHO) column as biomass burning proxy | STAC / AWS | **High (gap filling)** |
| **Fire** | Fire count within 50km radius, FRP (fire radiative power) | VIIRS FIRMS | **High (stubble burning)** |
| **Air mass trajectory** | 24h back-trajectory cluster (HYSPLIT) — for source region attribution | HYSPLIT / OpenAir | **Medium (Phase 2+)** |
| **Lag interactions** | Wind speed × PM2.5 (dispersion), Temperature × O3 (photochemistry), Humidity × PM2.5 (hygroscopic growth) | Generated | **High** |

### 11.3 Model Architecture (Ensemble)

| Model | Horizon | Role | Training Time | Inference Time | When to Use |
|-------|---------|------|---------------|----------------|-------------|
| **XGBoost** | 24h | Baseline, interpretable, fast | 2 hrs/city | < 50ms | Phase 2a, always-on |
| **Temporal Fusion Transformer** | 24h / 72h / 7d | Primary multi-horizon, attention-based interpretability | 6 hrs/city | 200ms | Phase 2b+ |
| **Prophet (seasonal)** | 7d–30d | Seasonal decomposition, holiday effects, uncertainty | 30 min/city | 5ms | Phase 2a (seasonal baseline) |
| **Spatial Kriging (PyKrige/GPyTorch)** | N/A | Spatial gap-filling between stations | 1 hr/grid | 100ms/grid | Phase 1 (continuous) |
| **Weighted Ensemble** | All | Meta-model: weighted average of XGBoost + TFT + Prophet; weights learned via Bayesian optimization | 1 hr/city | — | Phase 2b+ |

**Recommended Initialization (Phase 2a):**
1. Train XGBoost for each city (all pollutants) — shippable in 2 weeks
2. Add Prophet for seasonal decomposition baseline
3. Ensemble: XGBoost + Prophet equally weighted
4. Deploy with simple confidence intervals (quantile regression forests)

**Phase 2b Enhancement:**
1. Train Temporal Fusion Transformer per city/cluster (requires ~2 years training data)
2. Replace weighted average with learned Bayesian ensemble
3. Add uncertainty quantification via Monte Carlo dropout + quantile loss
4. Add drift detection (KS test / PSI on feature distributions)

### 11.4 Training Strategy

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Training window | Rolling 2 years | Captures seasonal patterns without data overload |
| Validation | Time-series split (last 3 months) | Prevents future data leakage |
| Retraining frequency | Weekly incremental + full monthly | Balances freshness vs computational cost |
| Minimum data for training | 6 months per city | Less than 6 months → use regional model (transfer learning) |
| Cold start | Regional model (cluster by climate zone) → fine-tune with city data | Cities with < 6 months data |
| Hyperparameter optimization | Bayesian optimization (Optuna) — quarterly | Avoids over-optimizing on stale data |
| Loss function | Quantile loss (0.05, 0.5, 0.95) + MAE | Quantile loss for confidence intervals |

### 11.5 Drift Detection & Retraining

| Drift Type | Detection Method | Threshold | Action |
|------------|-----------------|-----------|--------|
| **Data drift (features)** | Kolmogorov-Smirnov test / Population Stability Index on 7d vs 30d rolling distribution | PSI > 0.2 | Alert ML engineer; flag model for retraining |
| **Concept drift (target)** | Rolling MAE: compute 7d vs 30d average | 7d MAE > 1.5× 30d MAE | Auto-trigger retraining pipeline |
| **Seasonal events** | Known dates (Diwali, Holi, harvest seasons) | Calendar-based | Pre-scheduled retraining 1 week before |
| **Station drift** | Station offline for > 6h | — | Remove from training, fall back to Kriging + satellite |

### 11.6 Evaluation Metrics

| Metric | Target (24h) | Target (72h) | Target (7d) | Notes |
|--------|-------------|-------------|-------------|-------|
| **MAE (PM2.5)** | < 15 µg/m³ | < 25 µg/m³ | < 35 µg/m³ | Absolute accuracy |
| **RMSE (PM2.5)** | < 25 µg/m³ | < 35 µg/m³ | < 50 µg/m³ | Penalizes large errors |
| **Category Accuracy** | > 85% | > 75% | > 65% | Did we get the bin right? |
| **Severe+ Recall** | > 90% | > 85% | > 80% | Missed Severe = health risk |
| **False Alarm Rate** | < 10% | < 15% | < 20% | False alerts erode trust |
| **R²** | > 0.75 | > 0.60 | > 0.40 | Variance explained |
| **PINC (Prediction Interval Coverage)** | 0.85–0.95 | 0.80–0.95 | 0.75–0.95 | Are confidence intervals calibrated? |

### 11.7 MLOps Infrastructure

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Feature Store | Feast + Redis | Pre-computed features, consistent train/serve |
| Model Registry | MLflow | Versioning, lineage, metrics, artifact storage |
| Training Pipeline | Airflow DAG (weekly trigger) | Orchestrated retraining |
| Inference Pipeline | Airflow DAG (every 6h) | Batch forecast generation |
| Drift Monitoring | Evidently AI / whylogs | Automated drift detection + alerting |
| A/B Framework | MLflow + custom router | Champion/challenger evaluation |
| Experiment Tracking | MLflow + Weights & Biases (optional) | Hyperparameter sweeps |
| Model Serving | ONNX Runtime (CPU) + TorchServe (GPU) | Reduced latency, hardware-optimized |

---

## 12. Personalized Health Recommendation Engine

### 12.1 Architecture

Rule-based (Phase 3–4) → ML-assisted (Phase 5) → Reinforcement Learning (Phase 6+)

### 12.2 Input Schema

```json
{
  "forecast": {
    "pm25": 185.0,
    "pm10": 320.0,
    "no2": 55.0,
    "o3": 95.0,
    "aqi": 235,
    "category": "Very Poor",
    "valid_from": "2026-07-22T06:00:00Z",
    "valid_to": "2026-07-22T07:00:00Z"
  },
  "user_profile": {
    "age_group": "35-50",
    "has_asthma": true,
    "has_copd": false,
    "has_cardiac_condition": false,
    "is_pregnant": false,
    "outdoor_activity_level": "moderate",
    "uses_medication": true,
    "medication_type": "inhaler",
    "sensitivity_level": "high"
  },
  "context": {
    "planned_activity": "running",
    "planned_time": "2026-07-22T07:00:00Z",
    "indoor_outdoor": "outdoor",
    "location_type": "urban_traffic"
  }
}
```

### 12.3 Recommendation Logic

**Step 1: Determine risk level per user-pollutant combination**
| Pollutant | Asthma | COPD | Cardiac | Pregnancy | General |
|-----------|--------|------|---------|-----------|---------|
| PM2.5 | Very High | Very High | High | High | Medium |
| PM10 | High | High | Medium | Medium | Low |
| O3 | Very High | Very High | Medium | Medium | Medium |
| NO2 | High | High | Medium | Medium | Low |
| CO | Low | Low | Very High | Medium | Low |
| SO2 | Medium | Medium | Low | Low | Low |

**Step 2: Get WHO/CPCB/ICMR recommendation templates**

Each template has slots: `[time_range]`, `[activity]`, `[duration]`, `[action]`, `[medication]`

Templates by activity:
```
"running", "cycling", "outdoor_sports", "walking", "commuting", "children_outing", "school_sports"
```

**Step 3: Generate personalized output**
```json
{
  "recommendation_id": "rec_abc123",
  "timestamp": "2026-07-21T20:00:00Z",
  "message": "PM2.5 levels will be 'Severe' from 6–9 AM tomorrow. As someone with asthma, avoid outdoor running during these hours. Consider treadmill or indoor exercise. Keep your rescue inhaler accessible. If you must go out, wear an N95 mask.",
  "severity": "warning",
  "actions": [
    {"type": "avoid_outdoor", "time_range": "06:00-09:00", "alternative": "indoor"},
    {"type": "medication_reminder", "text": "Keep inhaler accessible"},
    {"type": "mask_recommendation", "mask_type": "N95"}
  ],
  "best_hours": [
    {"start": "16:00", "end": "18:00", "aqi_forecast": 140, "category": "Moderate"}
  ],
  "worst_hours": [
    {"start": "06:00", "end": "09:00", "aqi_forecast": 401, "category": "Severe"}
  ],
  "references": ["CPCB 2022 Health Advisory", "WHO Air Quality Guidelines 2021", "ICMR Asthma Management Guidelines"]
}
```

### 12.4 Standard Templates (Examples)

| AQI Category | General Population | Health-Sensitive | Activity-Specific |
|-------------|-------------------|------------------|-------------------|
| Good (0–50) | "Air quality is good. Enjoy outdoor activities." | "Air quality is good — safe for outdoor activity." | "Ideal for outdoor running/sports." |
| Satisfactory (51–100) | "Acceptable air quality. Sensitive individuals should limit prolonged outdoor exertion." | "Monitor symptoms if spending extended time outdoors." | "Safe for outdoor exercise. Consider morning or evening." |
| Moderate (101–200) | "Unhealthy for sensitive groups. Reduce prolonged outdoor exertion." | "Avoid prolonged outdoor exertion. Keep windows closed during peak hours (7–10 AM, 6–9 PM)." | "Consider indoor exercise today. If outdoors, reduce duration and intensity." |
| Poor (201–300) | "Health alert: everyone may experience effects. Avoid prolonged outdoor exertion." | "Avoid outdoor activity. Use N95 mask if outdoors. Ensure medication is accessible." | "Move workout indoors. Outdoor exercise not recommended." |
| Very Poor (301–400) | "Health warning: respiratory effects on prolonged exposure. Avoid all outdoor exertion." | "Stay indoors with windows sealed. Run air purifier. Keep rescue medication accessible." | "Do not exercise outdoors. Limit outdoor time to essential commutes only (with N95 mask)." |
| Severe (401–500) | "Health emergency: serious health effects. Remain indoors." | "Stay indoors. Do not step out unless emergency. Use N95/P100 mask. Contact doctor if symptoms worsen." | "All outdoor physical activity suspended." |

### 12.5 Future Enhancement (Phase 6+)

- **Reinforcement Learning personalization** using user feedback (did they follow advice? did symptoms occur? did they dismiss?)
- **Contextual bandits** to optimize recommendation content per user segment
- **Integration wearables** (heart rate, SpO2) for real-time exposure tracking
- **Day-ahead planning** email/digest with personalized hourly schedule

---

## 13. Alerting & Early Warning System

### 13.1 Alert Rule Engine

Architecture: **Configurable DSL** (not hardcoded if/else)

```yaml
# Example alert rule (stored as YAML in DB, parsed by rule engine)
alert_rule:
  id: "default_pm25_alert"
  name: "PM2.5 High Alert (Default)"
  trigger:
    when: "forecast.pm25 > threshold"
    threshold: 200
    horizon: "24h"
    aggregation: "max"
  user_filter:
    - health_profile.has_asthma == true
    - health_profile.sensitivity_level in ["high", "very_high"]
  notification:
    channels: ["push", "sms"]
    push_title: "🚨 High PM2.5 Alert for Tomorrow"
    push_body: "PM2.5 will reach {{forecast.pm25}} µg/m³ ({{forecast.category}}) tomorrow. {{recommendation}}"
    sms_body: "BHARATH AQI Alert: PM2.5 {{forecast.pm25}} tomorrow in {{city}}. Avoid outdoor activity. -BHARATH AQI"
    send_before_hours: 12
    cooldown_hours: 6
  escalation:
    if: "forecast.pm25 > 400"
    then:
      channels: ["push", "sms", "email"]
      repeat_every_hours: 3
      notify_admin: true
      broadcast_to_zone: true
```

### 13.2 Alert Timing

| Horizon | Purpose | Send Time |
|---------|---------|-----------|
| 24h ahead | Planning alert (day-ahead) | 8:00 PM previous day |
| 6h ahead | Confirmation alert (same-day) | 6:00 AM same day |
| 1h ahead | Urgent alert (imminent) | Rolling — when forecast crosses threshold |
| Real-time | Threshold breach (now-cast) | Immediate — when monitoring data exceeds threshold |

### 13.3 Alert Deduplication & Idempotency

- **Idempotency key:** `sha256(user_id + alert_rule_id + valid_from_date)`
- **Duplicate window:** 6 hours (configurable per rule)
- **Snooze:** User can snooze alerts for 1h / 4h / 24h / until next forecast cycle

### 13.4 Alert Effectiveness Metrics

| Metric | Target | Calculation |
|--------|--------|-------------|
| Precision | > 90% | TP / (TP + FP) |
| Recall (Severe+) | > 95% | TP / (TP + FN) |
| Open rate | > 35% (health-sensitive), > 20% (general) | Unique opens / unique sends |
| False alarm rate | < 10% | Alerts where actual AQI stayed below threshold |
| Snooze rate | < 15% | % of alerts snoozed (high = alert fatigue) |
| Feedback positive | > 80% | "Was this useful?" thumbs up % |

---

## 14. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Data Ingestion** | Apache Airflow (scheduling), Apache Kafka (streaming), Debezium CDC (DB changes) | Mature, Python-native, large community |
| **Schema Management** | Schema Registry (Avro) + Great Expectations (data quality) | Prevents schema drift, validates records |
| **Data Lake** | AWS S3 / GCP Cloud Storage | Cost-effective, scalable |
| **Time-Series DB** | TimescaleDB (PostgreSQL extension) | Hybrid: time-series + relational; continuous aggregates for dashboards |
| **Relational DB** | PostgreSQL (user profiles, alert rules, API keys) | Battle-tested, ACID compliant |
| **Cache** | Redis (API response cache, rate limiter backend, feature store) | Sub-millisecond, battle-tested |
| **Feature Store** | Feast + Redis | Consistent features for training and inference |
| **ML Framework** | PyTorch (TFT), XGBoost, Prophet, scikit-learn | Best-of-breed for each model type |
| **Model Serving** | ONNX Runtime (CPU), TorchServe (GPU), MLflow | Production-optimized serving |
| **MLOps** | MLflow, Evidently AI / whylogs, Optuna | Registry, drift, hyperparameter search |
| **Backend API** | FastAPI (Python) — async with asyncpg | High performance, auto-docs (OpenAPI), Pydantic validation |
| **Web Frontend** | Next.js 14+ (React), Tailwind CSS, Maplibre GL JS + PMTiles | SSR for SEO, vector tiles for scale, accessible design system |
| **Mobile** | Flutter 3.x | Cross-platform, good low-end device perf, Indic font support |
| **Map Tiles** | PMTiles (pre-generated heatmap tiles) + OpenStreetMap base | Cost-effective at scale, offline cacheable |
| **Charts** | Nivo / Recharts (web), Syncfusion / fl_chart (Flutter) | Accessible, customizable, good forecasting visualization |
| **Push** | Firebase Cloud Messaging (FCM) | Free, reliable, works on Android + iOS |
| **SMS** | Twilio | Reliable, good India delivery rates |
| **Email** | SendGrid / AWS SES | Scalable, deliverability analytics |
| **Auth** | OAuth2 + PKCE (Keycloak / Auth0 / Firebase Auth) | Industry standard, MFA support |
| **Infrastructure** | Kubernetes (EKS/GKE/AKS), Docker, Terraform | Cloud-agnostic, GitOps (ArgoCD) |
| **CI/CD** | GitHub Actions → Docker → ECR → ArgoCD | GitOps, automated rollback |
| **Monitoring** | Grafana, Prometheus, Sentry, PagerDuty | Full observability (metrics, traces, logs, alerts) |
| **DR/Backup** | Velero (K8s backup), cross-region DB replica, quarterly DR drills | RTO < 4h, RPO < 1h |

---

## 15. Implementation Plan (Phased Roadmap)

### 15.1 Timeline Overview

```
Phase 0:  Discovery & Planning              [Wk  1–5]
Phase 1:  Data Pipeline + MVP Dashboard     [Wk  6–12]
Phase 2a: Baseline Forecast (XGBoost 24h)   [Wk 13–17]
Phase 2b: Advanced Forecast (TFT + MLOps)   [Wk 18–23]
Phase 3:  Alerts + Personalization          [Wk 24–31]
Phase 4:  Mobile App + i18n + 7d Forecast  [Wk 32–40]
Phase 5:  Scale + Analytics + Public Launch [Wk 41–48]
Phase 6:  Post-Launch (Continuous)          [Wk 49+]

Total: ~48 weeks (11 months) to public launch
```

### 15.2 Phase 0 — Discovery & Planning (Weeks 1–5)

**Goal:** De-risk data access, set up infrastructure, finalize compliance, establish development foundation.

| Week | Deliverable | Owner | Dependencies |
|------|-------------|-------|-------------|
| 1–3 | CPCB/IMD data access MoU/LOI signed or fallback strategy confirmed | PM + Legal | — |
| 1–2 | DPDP compliance framework: consent flow design, DPIA template, DPO appointment, data retention/deletion policy | Legal + PM | — |
| 1–2 | CPCB NAQI formula implemented as Python package + test vectors (validated against CPCB bulletins) | ML Eng + Domain Expert | — |
| 1–3 | Infrastructure as Code: Terraform for VPC, K8s cluster, RDS (TimescaleDB), ElastiCache (Redis), S3, SQS, ECR | DevOps | Cloud account |
| 2–3 | CI/CD pipeline: GitHub Actions → Docker build → ECR → ArgoCD deploy to staging | DevOps | IaC ready |
| 2–3 | Design system: Tailwind theme, Maplibre setup, Color tokens (CPCB AQI hex codes), Component library starter | UX + FE | — |
| 2–3 | i18n framework (next-intl) + a11y checklist + screen reader test plan | FE + UX | — |
| 3–4 | Data quality specification: completeness, freshness, validity rules per source | Data Eng | Data source agreements |
| 3–4 | Alert DSL spec + evaluation test cases | Backend + ML | — |
| 4–5 | Team onboarding, architecture review, kickoff | All | All above |
| 5 | **Gate: Phase 0 Review — sign-off to proceed** | PM + Stakeholders | All above complete |

**Phase 0 Team:** PM (1), Legal (part-time), Data Eng (1), ML Eng (1), Backend (1), Frontend (1), UX (1), DevOps (1), Domain Expert (part-time)

### 15.3 Phase 1 — Data Pipeline & MVP Dashboard (Weeks 6–12)

**Goal:** Live AQI monitoring for top 50 Indian cities with confidence-scored hyperlocal heatmap.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 6–7 | Data ingestion pipeline: CPCB poller, OpenAQ poller, weather API poller → Kafka → TimescaleDB | Data Eng |
| 7–8 | Data quality pipeline: validation checks → dead letter queue + quality dashboard (completeness %, freshness, outlier rate per station) | Data Eng |
| 7–8 | Spatial interpolation: Kriging grid (5km resolution for top 50 cities) + confidence score | ML Eng |
| 8–9 | Satellite ingestion: Sentinel-5P AOD downloader + AOD-to-surface-PM2.5 converter (PBL height + RH correction) | Data Eng |
| 8–9 | AQI calculation service (CPCB NAQI formula) + API endpoint: `GET /api/v1/aqi/:city` | Backend |
| 8–10 | Backend API: FastAPI with asyncpg, Redis caching, rate limiting, `/aqi`, `/cities`, `/stations` endpoints | Backend |
| 9–10 | Web dashboard: Maplibre map with PMTiles heatmap overlay + station markers + city search + current location | FE |
| 10–11 | AQI detail panel: pollutant breakdown, last updated, confidence indicator | FE |
| 11 | Data quality dashboard (admin view): station online/offline, freshness, pipeline health | FE + Data Eng |
| 11–12 | End-to-end testing, staging deployment, perf baseline | QA + DevOps |
| 12 | **Gate: Phase 1 Demo — Live 50-city AQI dashboard** | All |

**Phase 1 Team:** Data Eng (2), ML Eng (1), Backend (2), FE (1), UX (1), DevOps (1), QA (1), Domain Expert (part-time)

### 15.4 Phase 2a — Baseline Forecasting (Weeks 13–17)

**Goal:** 24h AQI forecast for pilot cities using XGBoost + Prophet, with forecast display on dashboard.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 13 | Feature engineering pipeline: lag features, weather, temporal, spatial, satellite AOD → Feast feature store | ML Eng |
| 13–14 | XGBoost model training pipeline (Airflow DAG): all cities, all pollutants, with hyperparameter optimization (Optuna) | ML Eng |
| 14–15 | Prophet training for seasonal baseline + holiday effects | ML Eng |
| 15 | Ensemble: weighted average (XGBoost + Prophet) + quantile regression for confidence intervals | ML Eng |
| 15–16 | Inference pipeline (Airflow DAG every 6h): generate forecasts → store in TimescaleDB → Redis cache | ML Eng |
| 16 | Forecast API endpoint: `GET /api/v1/forecast/:city?horizon=24h` | Backend |
| 16–17 | Forecast display on dashboard: line chart with confidence bands + pollutant breakdown | FE |
| 17 | Model evaluation dashboard (admin): MAE/RMSE per city per pollutant, category accuracy, residual plots | FE + ML |
| 17 | **Gate: Phase 2a Demo — 24h forecast live for 10 pilot cities** | All |

**Phase 2a Team:** ML Eng (2), Backend (1), FE (1), QA (part-time)

### 15.5 Phase 2b — Advanced Forecasting & MLOps (Weeks 18–23)

**Goal:** TFT-based multi-horizon forecasting (24h/72h/7d), MLOps infrastructure, A/B testing, drift monitoring.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 18–19 | Temporal Fusion Transformer: data preparation, PyTorch Forecasting training pipeline (requires sufficient historical data; continue accumulating) | ML Eng (2) |
| 19–20 | Multi-horizon output: 24h (hourly), 72h (hourly), 7d (daily) | ML Eng |
| 20–21 | Drift detection pipeline (Evidently/whylogs): feature drift (KS test) + concept drift (MAE trending) + alerts | ML Eng |
| 21 | Champion/challenger A/B framework (MLflow + custom router): serve both models, compare metrics online | ML Eng |
| 21–22 | MLOps hardening: MLflow model registry, model lineage tracking, automated retraining trigger | ML Eng |
| 22–23 | API extensions: `/forecast` with 72h + 7d horizons, confidence intervals (P05, P50, P95) | Backend |
| 23 | Dashboard enhancements: horizon selector (24h/72h/7d), confidence band toggle, model version display | FE |
| 23 | **Gate: Phase 2b Demo — Multi-horizon forecasts + MLOps live** | All |

**Phase 2b Team:** ML Eng (2–3), Backend (1), FE (1), DevOps (part-time)

### 15.6 Phase 3 — Alerts & Personalization (Weeks 24–31)

**Goal:** Early warning system + personalized health recommendations.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 24 | Alert rule engine: DSL parser (YAML → evaluator) + threshold logic + user config persistence | Backend |
| 24–25 | Notification service: Firebase Cloud Messaging (push) + Twilio (SMS) + SendGrid (email) with idempotency keys | Backend |
| 25–26 | User profile system: signup, health profile schema (optional), consent collection per DPDP Act | Backend + FE |
| 26–27 | Recommendation engine (rule-based v1): pollutant-user sensitivity mapping, template rendering, best/worst hours | Backend + Domain Expert |
| 27–28 | Alert API + recommendation API: `POST /alerts/register`, `GET /recommendations/current` | Backend |
| 28–29 | Web dashboard alert settings: threshold configuration, notification channels, snooze, sensitivity | FE |
| 29–30 | Alert feedback loop: thumbs up/down + "Was this useful?" prompt | FE + Backend |
| 30–31 | Alert precision tuning: analyze false alarm rate, adjust thresholds per city/season | ML Eng + PM |
| 31 | **Gate: Phase 3 Demo — Alerts + Recommendations live for pilot users** | All |

**Phase 3 Team:** Backend (2), FE (1), ML Eng (1), Domain Expert (part-time), UX (part-time)

### 15.7 Phase 4 — Mobile App + i18n + 7d Forecast (Weeks 32–40)

**Goal:** Full-featured mobile app, multilingual support, 7-day forecast integration, accessibility audit.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 32–33 | Flutter app setup: project scaffolding, design system implementation, Maplibre Flutter integration | Mobile (2) |
| 33–35 | Mobile app: real-time AQI dashboard, city search, current location, station detail, AQI map with heatmap | Mobile |
| 35–37 | Mobile app: forecast graphs, alert settings, notification handling (FCM integration), health profile setup | Mobile |
| 37–39 | i18n content: Hindi + English + 8 regional languages — UI texts, notification templates, recommendation messages | FE + Mobile + i18n translator |
| 38–39 | 7-day forecast integration (from Phase 2b) into web + mobile dashboards | FE + Mobile |
| 39–40 | Accessibility audit (WCAG 2.1 AA): automated (axe-core, Lighthouse) + manual (screen reader, keyboard navigation) | QA + FE |
| 40 | Offline cache for mobile: last known AQI + 24h forecast cached locally, update on connectivity | Mobile |
| 40 | **Gate: Phase 4 Demo — Mobile app + multilingual + a11y compliant** | All |

**Phase 4 Team:** Mobile (2), FE (1), Backend (1), QA (1), UX (1), i18n translator (part-time)

### 15.8 Phase 5 — Scale, Analytics & Public Launch (Weeks 41–48)

**Goal:** Expand to 200+ cities, launch analytics dashboard for policymakers, security audit, public launch.

| Week | Deliverable | Owner |
|------|-------------|-------|
| 41–43 | Scale expansion: add 150+ cities (total 200+) with regional model transfer for cities with < 6 months data | ML Eng + Data Eng |
| 41–43 | Hyperlocal estimates: increase grid resolution to 2km for top 50 cities, 5km for rest | ML Eng |
| 43–45 | Policy analytics dashboard: hotspot detection (spatial clustering), seasonal trend analysis, year-over-year comparison, report generator (PDF/CSV) | FE + Backend |
| 44–45 | Public API: OpenAPI 3.0 spec, API key self-service, rate limiting, usage dashboard, documentation | Backend |
| 45–46 | Load testing: simulated 1M concurrent users → identify bottlenecks, vertical/horizontal scaling, CDN configuration | DevOps + QA |
| 46 | Security audit: penetration testing, DPDP compliance verification, vulnerability scan, dependency audit | Security consultant + DevOps |
| 46–47 | Accessibility compliance sign-off: WCAG 2.1 AA audit report, remediation of any violations | QA + FE |
| 47–48 | Soft launch (10,000 beta users): monitored rollout, feedback collection, hotfix | All |
| 48 | Public launch: marketing rollout, press release, app store submission, partner announcements | PM + Marketing |
| 48 | **Gate: Phase 5 Launch — Public availability** | All |

**Phase 5 Team:** Data Eng (1), ML Eng (2), Backend (2), FE (1), Mobile (1), DevOps (1), QA (1), PM (1), Marketing (part-time)

### 15.9 Phase 6 — Post-Launch & Continuous Improvement (Week 49+)

**Ongoing activities:**

| Frequency | Activity | Owner |
|-----------|----------|-------|
| Weekly | Model retraining pipeline (incremental) | ML Eng |
| Weekly | Drift monitoring review + retraining decisions | ML Eng |
| Bi-weekly | User feedback review → recommendation engine improvements | PM + Domain Expert |
| Monthly | Alert rule tuning (precision/recall per city/season) | ML Eng + PM |
| Monthly | Performance monitoring + infrastructure cost optimization | DevOps |
| Quarterly | Full model retraining (all cities, hyperparameter optimization) | ML Eng |
| Quarterly | DR drill (automated failover test) | DevOps |
| Quarterly | Security patch cycle | DevOps |
| Bi-annual | DPDP compliance audit | Legal + Security |
| Bi-annual | Accessibility re-audit | QA |

**Phase 6+ Future Features (Prioritized):**

| Feature | Priority | Phase | Est. Effort |
|---------|----------|-------|-------------|
| API for researchers (self-service, bulk data) | High | Q1 | 4 weeks |
| Low-cost sensor partnerships (Airveda, PurpleAir) | High | Q1-Q2 | 8 weeks |
| Policy simulation (odd-even, construction ban impact) | Medium | Q2 | 6 weeks |
| AI chatbot for AQI queries (RAG on guidelines + forecasts) | Medium | Q2 | 8 weeks |
| Wearable integration (HR, SpO2, estimated inhaled dose) | Low | Q3 | 12 weeks |
| School/office integration (auto advisories, group alerts) | Medium | Q2 | 6 weeks |
| Carbon source attribution (satellite + traffic data fusion) | Low | Q3 | 12 weeks |
| Reinforcement learning for recommendation personalization | Medium | Q3 | 8 weeks |

---

## 16. Team Structure

### 16.1 Core Team (Phase 0–5)

| Role | Headcount | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 | Key Skills |
|------|-----------|---------|---------|---------|---------|---------|---------|------------|
| Product Manager | 1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Requirements, stakeholder mgmt, data/AQI domain |
| Data Engineer | 2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Airflow, Kafka, TimescaleDB, Python, SQL |
| ML Engineer / Data Scientist | 2–3 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | XGBoost, TFT, PyTorch, time-series, spatial stats |
| Backend Engineer | 2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | FastAPI, PostgreSQL, Redis, notification systems |
| Frontend Engineer | 1–2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Next.js, React, Maplibre, Tailwind, i18n, a11y |
| Mobile Engineer | 1–2 | — | — | — | — | ✓ | ✓ | Flutter/Dart, FCM, offline cache, Maps |
| DevOps Engineer | 1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | K8s, Terraform, CI/CD, monitoring (Grafana/Prometheus) |
| UI/UX Designer | 1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Design systems, AQI data viz, a11y, user research |
| QA Engineer | 1 | — | ✓ | ✓ | ✓ | ✓ | ✓ | API testing, load testing, a11y audit, CI/CD integration |
| Domain Expert (Environment/Health) | 0.5 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | AQI standards, health guidelines, data validation |
| Legal (DPDP/Data) | 0.25 | ✓ | — | — | — | — | ✓ | DPDP compliance, data licensing, contract review |
| **Total** | **11.75–14.75** | | | | | | | |

### 16.2 Extended Team (Phase 5+)

| Role | Type | When |
|------|------|------|
| i18n Translators (8 languages) | Contract | Phase 4 |
| Security Auditor | Contract | Phase 5 |
| Technical Writer (API docs) | Contract | Phase 5 |
| Marketing Lead | FTE | Phase 5 |
| Customer Support (Level 1) | FTE/Outsource | Phase 5+ |

---

## 17. Risks & Mitigations

### 17.1 Risk Register

| # | Risk | Probability | Impact | Score (P×I) | Mitigation | Owner |
|---|------|------------|--------|-------------|------------|-------|
| R1 | **CPCB API access delayed or denied** | High | Critical | **High** | 1. OpenAQ already has ~200 Indian stations; 2. Satellite-only fallback (Sentinel-5P + MODIS AOD→PM2.5) with confidence scores; 3. MoU with SAFAR/IMD as alternative; 4. Partnership with third-party sensor networks (Airveda, PurpleAir, AirVisual) | PM |
| R2 | **Model accuracy degrades during extreme events** (stubble burning, Diwali) | High | High | **High** | 1. Add event-specific features (fire counts, festival calendar); 2. Pre-scheduled retraining 1 week before known events; 3. Dedicated extreme-event model (trained on Diwali/stubble years only) | ML Eng |
| R3 | **False alarms erode user trust** | Medium | High | **High** | 1. Alert precision target > 90% enforced via threshold tuning; 2. User-configurable sensitivity; 3. Alert feedback loop to measure and improve; 4. Conservative defaults, opt-in for stricter thresholds | PM + ML Eng |
| R4 | **Hyperlocal estimates are inaccurate** (Kriging + satellite interpolation) | High | Medium | **High** | 1. Publish confidence score (0–100%) for every grid cell; 2. User sees "low confidence" indicator; 3. Partnership with low-cost sensor networks for ground truth; 4. Tiered display: monitored (high conf) vs interpolated (low conf) | ML Eng + PM |
| R5 | **DPDP Act compliance failure** (health data = sensitive personal data) | Medium | Critical | **High** | 1. Phase 0 deliverable: full DPDP compliance framework; 2. Consent manager with granular opt-in/out; 3. Data minimization: store only necessary health attributes; 4. Right to erasure (full account deletion); 5. Breach notification plan (72h); 6. DPO assigned; 7. Bi-annual audit | Legal + PM |
| R6 | **Satellite AOD → surface PM2.5 conversion has high error** | High | Medium | **Medium-High** | 1. Use region-specific calibration coefficients (IGP vs coastal vs hilly); 2. Apply PBL height + RH correction; 3. Train on available ground stations; 4. Display confidence score | ML Eng + Domain Expert |
| R7 | **API rate limits / data licensing restrictions (OpenWeather, IQAir)** | Medium | Medium | **Medium** | 1. Negotiate paid tiers early; 2. Build caching layer (Redis + TimescaleDB continuous aggregates); 3. Use multiple weather data sources as fallback (IMD primary, OpenWeather secondary) | Data Eng + PM |
| R8 | **Low user adoption** | Medium | High | **Medium** | 1. Free AQI data tier (always free); 2. Partner with schools, RWAs (Resident Welfare Associations), government health programs; 3. Press outreach during peak pollution season (Oct–Feb); 4. Google Play Store / App Store optimization (India-specific keywords) | PM + Marketing |
| R9 | **TimescaleDB / PostgreSQL performance at scale** | Low | High | **Medium** | 1. Continuous aggregates pre-compute hourly/daily rollups; 2. Partition by city_id + time bucket; 3. Read replica for dashboard queries; 4. Connection pooling with PgBouncer | Data Eng + DevOps |
| R10 | **Multilingual content quality (8 languages)** | Medium | Medium | **Medium** | 1. Use professional translators (not machine translation for health/alert content); 2. Review cycle by native speakers for at least Hindi + top 3 regional languages; 3. Machine translation as fallback for less common languages with disclaimer | PM |
| R11 | **K8s cost overruns at scale** | Medium | Medium | **Medium** | 1. Use spot/preemptible instances for batch inference; 2. Horizontal Pod Autoscaler with HPA; 3. GPU nodes only for training (T4/L4 spot); 4. Regular cost review via KubeCost/Cast.ai | DevOps |
| R12 | **Insufficient historical data for ML models (new cities)** | High | Low | **Medium** | 1. Transfer learning: cluster cities by climate zone, train regional model, fine-tune with limited local data; 2. Simulated/ERA5 reanalysis data for initial training; 3. Simple regression baseline until 6 months of data collected | ML Eng |

### 17.2 Risk Monitoring Process

- Weekly risk review during standups (probability + impact re-assessment)
- Dedicated risk register in project management tool (Linear/Jira)
- Top 3 risks discussed in sprint retrospectives
- Quarterly risk deep-dive with mitigation effectiveness evaluation

---

## 18. Compliance & Governance

### 18.1 India DPDP Act 2023 Compliance

| Requirement | Implementation | Phase | Status |
|-------------|---------------|-------|--------|
| **Consent Manager** | Granular opt-in per data category (health profile, location, notification preferences); stored as timestamped consent records; revocable at any time | Phase 1 | To Do |
| **Purpose Limitation** | Data collected only for specified purposes (AQI personalization, alerts); no secondary use without fresh consent | Phase 1 | To Do |
| **Data Minimization** | Collect only: age group (not DOB), condition presence (binary, not medical records), medication type category. No collection of: full name (username optional), exact address (city/locality only), phone/email for auth only | Phase 1 | To Do |
| **Right to Erasure** | Full account deletion: PII removed within 30 days; pseudonymized health data retained for model improvement (opt-in) | Phase 1 | To Do |
| **Data Portability** | User can download their health profile + alert history as JSON/CSV | Phase 3 | To Do |
| **Breach Notification** | 72-hour notification to Data Protection Board + affected users; breach response plan documented | Phase 0 | To Do |
| **Data Protection Officer (DPO)** | Designate DPO (internal or outsourced); contact published in app + website | Phase 0 | To Do |
| **Data Protection Impact Assessment (DPIA)** | Conduct DPIA before processing health data; review annually | Phase 0 | To Do |
| **Data Retention Policy** | Raw AQI: 2 years; Aggregated: 10 years; User health profile: deleted within 30 days of account deletion; Alert logs: 1 year | Phase 1 | To Do |
| **Cross-border Data Transfer** | All AQI + user data stored in India (AWS/GCP India regions). Pseudonymized model artifacts may be stored globally for training (opt-out available) | Phase 0 | To Do |

### 18.2 Data Classification

| Classification | Examples | Storage | Encryption | Access Control |
|---------------|----------|---------|------------|----------------|
| **Public** | Current AQI, city-level forecasts, heatmap tiles | S3 + TimescaleDB (public API) | TLS in transit | Public (rate-limited) |
| **Internal** | Model weights, evaluation metrics, pipeline logs | S3 + MLflow | AES-256 at rest | Engineering team |
| **Confidential** | API keys, infrastructure config, alert rule templates | Secrets Manager + K8s Secrets | AES-256 at rest | DevOps + Backend |
| **Sensitive Personal** | Health profile (asthma, cardiac, pregnancy, age group) | PostgreSQL (encrypted column) | AES-256 at rest + column-level encryption | User only + Admin (with explicit need + audit) |
| **Regulated** | DPDP consent records, data deletion logs, breach response plans | PostgreSQL (append-only) | AES-256 at rest + audit trail | Legal + DPO |

### 18.3 Accessibility (WCAG 2.1 AA)

| Requirement | Implementation | Audit Method |
|-------------|---------------|--------------|
| **Color contrast** | AQI category colors (CPCB standard) must pass 4.5:1 ratio; provide text labels alongside colors | Automated (axe-core) + manual |
| **Keyboard navigation** | All interactive elements reachable and operable via keyboard | Manual |
| **Screen reader** | ARIA labels on all interactive/focusable elements; semantic HTML; alt text on map + charts | Manual (VoiceOver / NVDA) |
| **Motion / animation** | `prefers-reduced-motion` respected for animations | Automated |
| **Text size** | 200% text zoom without loss of content or functionality | Manual |
| **Charts accessibility** | Data table rowwise/columnwise alongside charts; `aria-label` with summary | Manual |

### 18.4 Audit Logging

| Event | Logged Data | Retention | Immutable |
|-------|-------------|-----------|-----------|
| PII access (admin) | Who, what, when, why | 2 years | Yes (append-only table) |
| Model prediction served | Input features hash, model version, output AQI, user city | 1 year | Yes |
| Alert sent | User_id, alert_rule_id, channel, timestamp, forecast used | 1 year | Yes |
| Profile change | User_id, field changed, old value hash, timestamp | 2 years | Yes |
| Account deletion | User_id, data categories deleted, timestamp | 2 years (pseudonymized) | Yes |

---

## 19. KPIs & Success Measurement

### 19.1 Product KPIs

| KPI | Measurement | Phase 1 (MVP) | Phase 3 (Alerts) | Phase 5 (Launch) | Phase 6 (Mature) |
|-----|-------------|---------------|-----------------|-----------------|-----------------|
| Cities with live AQI | Count | 50 | 80 | 200 | 300+ |
| Forecast accuracy (MAE 24h PM2.5) | µg/m³ | N/A | < 20 | < 15 | < 12 |
| Forecast accuracy (Category 24h) | % | N/A | > 80 | > 85 | > 90 |
| Alert precision | % | N/A | > 85 | > 90 | > 92 |
| Alert lead time (avg) | Hours | N/A | 8 | 12 | 18 |
| Alert open rate (health-sensitive) | % | N/A | > 25 | > 35 | > 40 |
| MAU (Monthly Active Users) | Count | 1,000 (alpha) | 10,000 (beta) | 100,000 | 500,000+ |
| DAU/MAU ratio | Ratio | N/A | > 0.2 | > 0.25 | > 0.30 |
| User-reported behavior change | % survey | N/A | > 40 | > 50 | > 60 |
| System uptime (API) | % | 99.5 | 99.5 | 99.9 | 99.95 |
| Data freshness (p95) | Minutes | < 30 | < 15 | < 15 | < 10 |
| API response time (p95 dashboard) | ms | < 500 | < 400 | < 300 | < 200 |

### 19.2 Business KPIs

| KPI | Year 1 Target | Year 2 Target | Measurement |
|-----|---------------|---------------|-------------|
| Premium users (paid) | 5,000 | 25,000 | Stripe/Razorpay |
| B2B API subscribers | 20 | 100 | API key dashboard |
| B2G contracts | 3 | 10 | Signed agreements |
| MRR | ₹5L/month | ₹25L/month | Revenue tracking |
| Platform uptime SLA | 99.5% | 99.9% | Grafana |

### 19.3 Health Impact KPIs (Long-term)

- Self-reported reduction in outdoor exposure during high-pollution days (target: > 60% reduction for health-sensitive users)
- Self-reported reduction in respiratory symptom days (survey 6-month recall)
- School absenteeism tracking in partner schools (correlation with alert compliance)

---

## 20. Future Enhancements (Post Phase 6)

| Feature | Description | Effort | Priority |
|---------|-------------|--------|----------|
| **Low-cost sensor partnerships** | Integrate Airveda, PurpleAir, uRADMonitor for hyperlocal density; crowdsourced data with quality scoring | 8 weeks | High |
| **Policy simulation** | "What if" engine: predict AQI impact of odd-even, construction ban, GRAP stage changes using historical analogs + ML | 6 weeks | Medium |
| **AI Chatbot** | RAG chatbot on CPCB/WHO guidelines + forecast data: "Is it safe to jog in Lodhi Garden right now?" | 8 weeks | Medium |
| **Wearable integration** | Apple Watch / Fitbit / smartwatch — real-time personal exposure estimate; HR + SpO2 + estimated inhaled dose | 12 weeks | Low |
| **Indoor AQI** | Partnership with indoor sensor brands; indoor air quality overlay on map | 6 weeks | Medium |
| **School/HR integration** | Automated advisories to school systems and corporate HR; group alert management | 6 weeks | Medium |
| **Carbon source attribution** | Identify source contributions (traffic, biomass burning, industry, dust) using satellite + CMAQ/WRF-Chem modeling | 16 weeks | Low |
| **Mobile widget** | AQI widget for Android/iOS home screen | 2 weeks | High |
| **Alexa/Google Home** | "Alexa, what's the AQI in Delhi tomorrow?" | 4 weeks | Low |
| **Blockchain-based open data** | Immutable bulletins for research integrity (future) | 8 weeks | Low |

---

## 21. Appendices

### A. CPCB NAQI Calculation — Reference Implementation

```python
# India NAQI calculation (CPCB 2014 notification)
# https://cpcb.nic.in/displaypdf.php?id=aG93LXRvLW1lYXN1cmUtYS9Bbm5leHVyZS1YLnBkZg==

BREAKPOINTS = {
    "pm25": {
        "bins": [0, 30, 60, 90, 120, 250, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    },
    "pm10": {
        "bins": [0, 100, 250, 350, 430, 500, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    },
    "no2": {
        "bins": [0, 40, 80, 180, 280, 400, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    },
    "o3": {
        "bins": [0, 50, 100, 168, 208, 748, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    },
    "co": {
        "bins": [0, 1.0, 2.0, 10.0, 17.0, 34.0, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    },
    "so2": {
        "bins": [0, 40, 80, 380, 800, 1600, float("inf")],
        "aqi":  [0, 50, 100, 200, 300, 400, 500]
    }
}

CATEGORIES = [
    {"name": "Good", "range": (0, 50), "color": "#00E400"},
    {"name": "Satisfactory", "range": (51, 100), "color": "#FFE74C"},
    {"name": "Moderate", "range": (101, 200), "color": "#FF7E00"},
    {"name": "Poor", "range": (201, 300), "color": "#FF0000"},
    {"name": "Very Poor", "range": (301, 400), "color": "#8F3F97"},
    {"name": "Severe", "range": (401, 500), "color": "#7E0023"}
]

def compute_sub_index(concentration, pollutant):
    bins = BREAKPOINTS[pollutant]["bins"]
    aqi = BREAKPOINTS[pollutant]["aqi"]

    for i in range(len(bins) - 1):
        if bins[i] <= concentration <= bins[i + 1]:
            return ((aqi[i + 1] - aqi[i]) / (bins[i + 1] - bins[i])) * (concentration - bins[i]) + aqi[i]
    return 500

def compute_aqi(concentrations):
    sub_indices = [compute_sub_index(conc, pol) for pol, conc in concentrations.items()]
    return max(sub_indices)

def get_category(aqi_value):
    for cat in CATEGORIES:
        if cat["range"][0] <= aqi_value <= cat["range"][1]:
            return cat
    return CATEGORIES[-1]
```

### B. Phase Dependency Graph

```
Phase 0 ──► Phase 1 ──► Phase 2a ──► Phase 2b ──► Phase 3 ──► Phase 4 ──► Phase 5 ──► Phase 6
  │            │             │             │            │            │            │
  │            ▼             │             │            │            │            │
  │     Data Quality     ◄──┘             │            │            │            │
  │         │                             │            │            │            │
  │         ▼                             ▼            │            │            │
  │     Spatial Kriging ◄──────────── Model Features  │            │            │
  │                                                     │            │            │
  ▼                                                     ▼            │            │
DPPD Framework ◄────────────────────────────────── Alert DSL ──────────┘ (Phase 3)│
  │                                                                               │
  └────────────────────────────────────────────────────────────────► Phase 5 (a11y audit)
```

### C. Glossary

| Term | Definition |
|------|------------|
| AQI | Air Quality Index |
| CPCB | Central Pollution Control Board (India) |
| NAQI | National Air Quality Index (India-specific AQI formula) |
| SAFAR | System of Air Quality Forecasting and Research (India) |
| IMD | India Meteorological Department |
| AOD | Aerosol Optical Depth |
| PBL | Planetary Boundary Layer |
| Kriging | Spatial interpolation method (Gaussian process regression) |
| TFT | Temporal Fusion Transformer (multi-horizon forecasting model) |
| GRU | Gated Recurrent Unit (RNN variant) |
| DPDP Act | Digital Personal Data Protection Act 2023 (India) |
| DPIA | Data Protection Impact Assessment |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| GRAP | Graded Response Action Plan (India pollution emergency plan) |
| SBCB | Stubble Burning |
| FRP | Fire Radiative Power |
| MAE | Mean Absolute Error |
| RMSE | Root Mean Square Error |

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | | | |
| Engineering Lead | | | |
| Data Science Lead | | | |
| Legal / Compliance | | | |
| Executive Sponsor | | | |

---

*Document prepared by the BHARATH AQI Product Team. For questions, contact: [pm@bharathaqi.in]*
