# Vatavaran: Delhi environmental intelligence
FastAPI + PostgreSQL + Next.js. Collects real readings hourly; shows nothing it has not collected.

## Run
1. `cp .env.example .env` and set `OPENAQ_API_KEY` (free, https://explore.openaq.org) and optionally `FIRMS_MAP_KEY` (https://firms.modaps.eosdis.nasa.gov/api/).
2. `docker compose up --build`
3. Open http://localhost:3000, press **Collect now**. API docs: http://localhost:8000/docs
4. Tests: `cd backend && pip install -r requirements.txt && pytest`

## Data sources (what is and is not integrated)
- OpenAQ v3 (requires key): station PM2.5/PM10/NO2/SO2/CO/O3, labelled `live`. Many Delhi CPCB stations are relayed through OpenAQ.
- Open-Meteo: temperature, humidity, wind, rain. **IMD is not integrated** (no public machine API).
- NASA FIRMS (requires key): VIIRS fire hotspots, Delhi plus Punjab/Haryana.
- **Not integrated:** direct CPCB and data.gov.in feeds, traffic data.
- Forecasts, anomalies, exposure and route figures are model estimates, labelled as such. Nothing is simulated or seeded.
- ML needs 72+ hourly points before it trains; before that, pages say so. Hourly collection starts when the API starts.
