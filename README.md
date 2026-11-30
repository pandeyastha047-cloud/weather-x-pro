
<div align="center">

# 🌦️ WEATHER X PRO

**A real-time weather dashboard with a futuristic glassmorphism interface.**
Live conditions, GPS detection, 7-day forecast, smart alerts, interactive charts and a rain radar map, all in a single HTML file.

</div>

---

## 📖 Table of contents

- [About](#-about)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Data sources](#-data-sources)
- [Getting started](#-getting-started)
- [Deploy on GitHub Pages](#-deploy-on-github-pages)
- [How the alerts work](#-how-the-alerts-work)
- [Troubleshooting](#-troubleshooting)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [Credits](#-credits)
- [License](#-license)

---

## 🚀 About

WEATHER X PRO shows accurate, live weather for wherever you are, or for any city you search. It needs **no build step, no backend and no API keys**: open the file, allow location access and the dashboard loads with real data.

Every number on screen comes from a live API. If a request fails, the app shows a clear error and a retry button. It never shows made-up weather.

---

## ✨ Features

### 🌡️ Live weather
- Temperature and feels-like temperature
- Humidity, pressure, cloud cover and dew point
- Wind speed, direction and gusts
- Visibility and UV index
- Sunrise and sunset times
- Air quality (US AQI) where available

### 📍 Location
- One-click GPS detection using the browser Geolocation API, with permission
- City search with suggestions and search history
- City, country and coordinates shown on screen

### 📅 Forecast and analytics
- Hourly forecast for the next 24 hours
- 7-day forecast with temperature ranges and rain chances
- Interactive charts for temperature, humidity, wind and rain probability
- Today vs tomorrow side-by-side comparison

### ⚠️ Alerts and smart advisor
- Alerts for thunderstorms, heavy rain, heatwaves, cold waves and strong wind, each with a severity level and source
- Advice on clothing, umbrella, outdoor activities, travel, sun protection and air quality

### 🗺️ Weather map
- Interactive OpenStreetMap
- Live rain radar layer
- Cloud layer from satellite imagery

### 💎 Extras
- Auto-refresh every 10 minutes with a "last updated" time
- Favourite cities and a multi-city comparison table
- Celsius / Fahrenheit switch
- Light and dark mode
- Browser notifications for new alerts
- Animated sky backgrounds that match the current weather
- Responsive layout for mobile, tablet and desktop

---

## 🛠️ Tech stack

| Area | Technology |
| --- | --- |
| UI | React 18, written with `htm` (no build step) |
| Styling | Modern CSS, glassmorphism, CSS variables for theming |
| Charts | Custom interactive SVG charts |
| Map | Leaflet with OpenStreetMap tiles |
| Storage | Browser `localStorage` for favourites, history and settings |

---

## 🌐 Data sources

| Purpose | Service |
| --- | --- |
| Weather and forecast | [Open-Meteo](https://open-meteo.com/) |
| Air quality | [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) |
| City search | [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) |
| GPS to city name | [OpenStreetMap Nominatim](https://nominatim.org/) |
| Map and radar | [Leaflet](https://leafletjs.com/), OpenStreetMap, [RainViewer](https://www.rainviewer.com/api.html) |

All of these are free to use without an API key.

---

## ⚡ Getting started

### Prerequisites
- A modern browser (Chrome, Edge, Firefox or Safari)
- An internet connection
- [VS Code](https://code.visualstudio.com/) with the **Live Server** extension (recommended)

### Run it locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/weather-x-pro.git
   cd weather-x-pro
   ```

2. **Start a local server**

   With VS Code: right-click `index.html` and choose **Open with Live Server**.

   Or from a terminal:
   ```bash
   npx serve .
   ```

3. **Open the app** in your browser (for example `http://localhost:5500`) and click **Allow** when it asks for your location.

> Browsers only allow GPS on `localhost` or HTTPS. If you open the file directly with `file://`, location detection may be blocked. Searching for a city always works.

---

## 🌍 Deploy on GitHub Pages

1. Push the project to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After about a minute, your app is live at:
   ```
   https://<your-username>.github.io/weather-x-pro/
   ```

GitHub Pages uses HTTPS, so GPS detection works there.

---

## 🚨 How the alerts work

Open-Meteo does not provide an official warning or flood feed. The alerts in this app are **calculated from the real forecast data** using simple thresholds:

| Alert | Triggers when |
| --- | --- |
| Thunderstorm | Thunderstorm weather codes appear in the next 24 hours |
| Heavy rainfall | 30 mm or more in 24 hours, or 10 mm or more in one hour |
| Heatwave | Daily highs of 40°C or more in the next 3 days |
| Cold wave | Daily lows of 2°C or less in the next 3 days |
| Strong wind | Gusts of 60 km/h or more in the next 48 hours |

Each alert states its source, so it is never mistaken for an official warning. For official warnings, check your national weather service or the [WMO Severe Weather Information Centre](https://severeweather.wmo.int).

---

## 🔧 Troubleshooting

| Problem | Fix |
| --- | --- |
| Page is blank | Check your internet connection. React and the map load from the web. Open the browser console (`F12`) to see any error. |
| Location is blocked | Click the lock icon next to the address bar and set **Location** to **Allow**, or search for a city instead. |
| "Code language not supported" in VS Code | This comes from the Code Runner extension. Use **Live Server** instead. |
| Radar layer does not appear | The radar service may be temporarily unavailable. The rest of the app keeps working. |

---

## ⚠️ Limitations

- Temperature and wind map layers are not included, because they need a paid API key.
- Favourites, history and settings are saved only in your own browser.
- Icons are emoji rather than an icon library.

---

## 🗺️ Roadmap

- [ ] Official alerts for specific countries through a small backend
- [ ] Temperature and wind map layers
- [ ] Vite project with separate components
- [ ] Installable PWA with background notifications
- [ ] Hindi and other language support

---

## 🙏 Credits

- Weather data by [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Radar and satellite imagery by [RainViewer](https://www.rainviewer.com/)
- Map library by [Leaflet](https://leafletjs.com/)

---

## 📄 License

Released under the [MIT License](LICENSE).

---

<div align="center">

Made with ❤️ by **Astha Pandey**

If you like this project, give it a ⭐ on GitHub.

</div>
