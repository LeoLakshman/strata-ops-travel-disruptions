---
title: Strata Ops - U.S. Travel Disruption Intelligence
emoji: ✈️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
license: mit
---

<div align="center">

# ✈️ Strata Ops
### U.S. Corporate Travel Disruption Intelligence

**One intelligent dashboard for real-time travel risk, evidence traceability, and operational decision support.**

[![🚀 Open the Live App](https://img.shields.io/badge/🚀_OPEN_LIVE_APP-Strata_Ops-2563eb?style=for-the-badge)](https://strata-ops-travel-disruptions.onrender.com/)

### 👉 [Launch Strata Ops](https://strata-ops-travel-disruptions.onrender.com/) 👈

*Live deployment · Assess a route · Explore real-time disruption intelligence*

</div>

---

## 🌟 What is Strata Ops?

Corporate travel teams often have to piece together disruption information from many different sources. Strata Ops brings live government and atmospheric telemetry into one operational dashboard, helping teams assess U.S. domestic routes, understand the evidence behind risk, and identify practical next steps.

> **Start here:** [Open the live Strata Ops dashboard](https://strata-ops-travel-disruptions.onrender.com/) and try a route assessment.

## 🛰️ Live Data Sources

The application retrieves real-world data from four external sources:

| Source | What it provides |
|---|---|
| **FAA Command Center (NAS Status)** | Ground stops, Ground Delay Programs, airport delays, and closures. |
| **NOAA National Weather Service (NWS)** | Active weather warnings, watches, and advisories. |
| **NOAA Aviation Weather Center (AWC)** | METAR observations, TAF forecasts, and aviation weather advisories. |
| **Open-Meteo** | Hourly weather forecasts for departure, destination, and route corridor. |

## 🧠 How the Intelligence Works

1. **Risk fusion:** Combines airspace, terminal weather, and en-route conditions into an operational risk assessment and delay, cancellation, and connection vulnerability estimates.
2. **Evidence and actions:** Connects insights to source telemetry, distinguishes observed conditions from forecasts, and provides practical actions for travelers and operations teams.
3. **AI-assisted synthesis:** Google Gemini can generate operational briefings and scenario analysis. Without a Gemini key, the built-in AeroGuard engine continues to provide assessments and guidance.

## ✨ Key Capabilities

- **Nationwide airport and city search** with airport codes, city names, and aliases.
- **Live route assessments** with risk indicators and hour-by-hour weather outlooks.
- **Alternative route evaluation**, including nearby airports, connecting hubs, and driving options where applicable.
- **Journey Companion assistant** for route questions, disruption recovery suggestions, and stakeholder update drafts.
- **What-if scenarios** to explore how changing weather or operational conditions could affect risk.
- **Roadway planning** with route preferences, waypoint stops, and lodging contingencies.
- **Traceable evidence** to inspect source details behind risk insights.
- **Exportable ops briefings** for sharing or printing.

## 🚀 Try the Live App

**[Launch Strata Ops →](https://strata-ops-travel-disruptions.onrender.com/)**

No Gemini API key is needed to access public telemetry and the built-in assessment engine. Gemini-powered synthesis is optional.

## 🛠️ Run Locally

### Prerequisites

- Python 3.10+ (tested on Python 3.11)
- A modern web browser

### Quick start

```bash
./run.sh
```

### Manual setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Optional: configure Gemini
cp .env.example .env
# Set GEMINI_API_KEY in .env, or configure it in the app

python main.py
```

Open **http://localhost:8000**. Interactive API documentation is available at **http://localhost:8000/docs**.

## 🧪 Tests

```bash
PYTHONPATH=. .venv/bin/pytest tests/test_disruption_engine.py -v
```

The suite covers airport resolution, route geometry, FAA and weather parsing, risk fusion, uncertainty analysis, roadway routing, and stay-service generation.

## 📁 Project Structure

```text
├── app/
│   ├── airports.py
│   ├── main.py
│   ├── models.py
│   ├── services/             # FAA, aviation weather, NWS, and forecast integrations
│   └── ai/                   # Risk fusion, synthesis, and Gemini client
├── static/                   # Dashboard UI, JavaScript, and styles
├── tests/
├── .env.example
├── requirements.txt
├── run.sh
├── main.py
└── README.md
```

## 🛣️ Future Production Considerations

Potential next steps include inbound aircraft tracking, corporate booking/GDS integrations, automated notifications, historical flight-data model calibration, and caching/resiliency improvements.

---

<div align="center">

**Ready to explore?**

[![Open the live Strata Ops dashboard](https://img.shields.io/badge/✈️_LAUNCH_STRATA_OPS-Live_App-4f46e5?style=for-the-badge)](https://strata-ops-travel-disruptions.onrender.com/)

</div>

---

<!-- repo-gardener:start -->
<sub>Automated hygiene check by **repo-gardener** · Last verified: 2026-12-23 06:23 UTC · Markdown docs audited: 1 · Checks passed: 5/5</sub>
<!-- repo-gardener:end -->
