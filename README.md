# UK Weather Mapping – Assignment 1

This repository contains a Jupyter notebook that fetches live weather data for major UK cities and visualises it through a suite of static and interactive maps. The project combines Python-based data processing with geospatial libraries to communicate real-time temperature, precipitation, wind, and general conditions across the country.

## Features
- Live data ingestion from the OpenWeatherMap API for 30+ UK cities.
- Static Cartopy maps highlighting temperature, weather type, and combined rainfall/wind conditions.
- Interactive Folium web map with clustered city markers and rich pop-up details.
- Resilient request helpers with simple retry logic to mitigate transient API failures.
- Narrative report covering the research context, data sources, API usage, and design decisions.

## Getting Started

### Prerequisites
- Python 3.10 or newer.
- A valid OpenWeatherMap API key.
- JupyterLab or Jupyter Notebook for running `Assignment1.ipynb`.

### Installation
1. Clone or download this repository.
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
3. Install required packages:
   ```bash
   pip install requests pandas matplotlib cartopy folium numpy
   ```

### Configuration
To avoid hardcoding secrets, export your OpenWeatherMap API key before launching Jupyter:
```bash
setx OPENWEATHER_API_KEY "your-key-here"        # Windows (new terminal required)
export OPENWEATHER_API_KEY="your-key-here"      # macOS / Linux
```
Update the notebook to read `os.environ["OPENWEATHER_API_KEY"]` instead of embedding the key directly.

## Running the Notebook
1. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `Assignment1.ipynb`.
3. Run the cells sequentially. Each execution will perform live API calls, so rate limits may apply.
4. Interactive Folium outputs display inline within the notebook; export to HTML if you want a standalone map.

## Project Structure
- `Assignment1.ipynb` – Main notebook with code, analysis, and visualisations.
- `Assignment1.html` – Pre-rendered notebook export for quick review (optional).
- `README.md` – Project documentation (this file).

## Known Issues & Future Enhancements
- The notebook currently stores the API key in plain text; switch to environment variables for security.
- OpenWeatherMap rate limiting can cause incomplete datasets; consider caching responses or staggering requests.
- City lists include duplicates and do not de-duplicate responses.
- Static legends use fixed colour bins; consider dynamic scales or colour bars for clarity.
- Additional testing around network failures and null data would improve robustness.


