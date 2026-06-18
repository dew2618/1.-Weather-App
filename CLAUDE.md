# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla JavaScript single-page weather lookup app. No build system, no package manager, no dependencies — open `index.html` directly in a browser or serve it with any static file server.

## Running the App

```bash
# Quickest option — Python built-in server
python3 -m http.server 8080
# Then open http://localhost:8080
```

No build step, no `npm install`. There is no test suite or linter configured.

## Architecture

Three files do everything:

- **`index.html`** — static shell with placeholder values (Bangkok, 32°C, 50%). The `.weather` and `.error` divs start hidden; `app.js` toggles them via `style.display`.
- **`app.js`** — all runtime logic. One async function `checkWeather(city)` fetches from OpenWeatherMap, updates the DOM directly, and swaps the weather icon. Triggered by a click listener on the search button.
- **`style.css`** — self-contained styling; no preprocessor.

## API Integration

- **Endpoint:** `https://api.openweathermap.org/data/2.5/weather?units=metric&q=<city>&appid=<key>`
- **Units:** metric (Celsius, km/h)
- **Error handling:** only 404 (invalid city) is caught — network failures are unhandled
- **Icon mapping:** `data.weather[0].main` is matched against five string literals (`Clouds`, `Clear`, `Rain`, `Drizzle`, `Mist`) to pick an image from `/images/`. `Snow`, `Thunderstorm`, and other conditions fall through without updating the icon.

## Key Conventions

- DOM is queried by CSS class selectors (`.city`, `.temp`, `.humidity`, `.wind`, `.weather-icon`, `.weather`, `.error`). Renaming these in HTML requires matching changes in `app.js`.
- The API key is hardcoded in `app.js` line 1. Treat it as a dev/demo key — do not rotate or move it without updating that line.
- Wind speed is displayed as `km/h` but the OpenWeatherMap metric response actually returns **m/s**. This is a pre-existing label bug in the UI.
