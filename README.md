# Weather-Aware Truck Routing

React + Django assessment project.

## Run locally
Backend:
```bash
cd backend
python -m venv venv
# Windows: venv\\Scripts\\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py runserver
```
Frontend (new terminal):
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. Backend: http://127.0.0.1:8000.

## Features
Origin/destination, departure date/time, load weight, 10/25/50-mile checkpoints, up to three OSRM route alternatives, estimated-arrival weather from Open-Meteo, assessment risk/load rules, ranked recommendations, Leaflet route map and forecast offset slider.

## API
POST `/api/plan/` with JSON:
```json
{"origin":"Dallas, TX","destination":"Houston, TX","departure":"2026-12-27T08:00","load_weight":25000,"interval_miles":25,"forecast_offset":0}
```

## Important limitations
OSRM's public demo server is not a truck-specific routing engine and does not account for bridge heights, legal truck restrictions or weight limits. It may return fewer than three alternatives; the app displays the actual number rather than inventing routes. OpenStreetMap Nominatim and Open-Meteo are public services with usage/availability limits. Weather is matched to the nearest hourly forecast at each checkpoint's estimated arrival time. The forecast slider shifts the weather sample window by 0–48 hours.

## Risk rules
Wind: <25 low, 25–34 moderate, 35–44 high, 45–54 severe, >=55 no travel.
Rain (in/hr): <0.10 low, 0.10–<0.25 moderate, 0.25–<0.50 high, 0.50–<=1.00 severe, >1.00 no travel.
Snow (in/hr): <0.5 low, 0.5–<1 moderate, 1–<2 high, 2–<=3 severe, >3 no travel.
Load: wind >=55 => no travel; wind 45–54 and load >30,000 lb => no travel; wind 35–44 and load >40,000 lb => severe.
Route ranking: fewest severe miles, fewest high miles, lowest average risk, shortest travel time.

## Publish to GitHub
Create an empty GitHub repository, then run from this folder:
```bash
git init
git add .
git commit -m "Build weather-aware truck routing assessment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/weather-aware-truck-routing.git
git push -u origin main
```
Replace YOUR_USERNAME. Never commit secrets. This package has not been pushed to GitHub; you must push it from your own account.

## Hosting
Suggested: frontend on Vercel/Netlify; backend on Render/Railway. Set frontend `VITE_API_URL` to the deployed backend URL and add the deployed frontend origin to Django `CORS_ALLOWED_ORIGINS`.
