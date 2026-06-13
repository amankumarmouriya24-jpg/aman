# code crakers

## Budget Trip Planner

A simple Flask web app for comparing affordable destinations, estimating trip costs, and generating a lightweight day-by-day itinerary.

## Features

- Destination cards with daily cost, transport estimate, and best season
- Trip planner form for destination, duration, travelers, and travel style
- Budget breakdown with a 10% buffer
- Generated day-by-day itinerary
- Hotel, transport, and destination recommendation pages

## Project Structure

```text
budget-trip-planner/
|-- app.py
|-- requirements.txt
|-- README.md
|-- .gitignore
|-- static/
|-- templates/
|-- data/
`-- docs/
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Data

The planner uses JSON files in `data/`:

- `destinations.json`
- `hotels.json`
- `transport.json`

You can expand those files to add new cities, hotels, routes, and activities.
