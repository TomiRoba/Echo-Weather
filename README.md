# Echo Weather

English | [Русский](README.ru.md)

A weather app for Android in a "liquid glass" style: light and dark glass themes, a living animated sky,
a home screen widget, and careful background work that uses very little battery.

<p>
  <img src="docs/screenshot-en.png" width="240" alt="English" />
  <img src="docs/screenshot-ru.png" width="240" alt="Русский" />
  <img src="docs/screenshot-uz.png" width="240" alt="Oʻzbekcha" />
</p>

## Features

- **Weather where you are.** Your location is determined once per launch (`BALANCED_POWER`, no constant GPS),
  and the place name comes from the system geocoder. Outside the supported region the app shows Tashkent
  with a hint. You can also pick any of 24 cities by hand.
- **7-day forecast** with temperature ranges, and an hourly forecast for 24 hours (with sunrise and sunset).
- **Chances for every hour and day:** rain, snow, sun. The chance of precipitation is split into rain and snow
  by the forecast amounts (or by temperature). "Sun" is the share of clear sky for an hour, and the share of
  sunny hours in the daylight for a day.
- **Day details** (tap a day): a temperature chart with the chance of precipitation, an hourly table,
  wind and gusts, UV, precipitation, sunrise and sunset.
- **Tiles:** feels-like temperature, UV index, wind (compass), sunrise/sunset, precipitation, humidity
  and dew point, visibility, pressure (mmHg), air quality (US AQI, PM2.5, PM10).
- **Three languages:** English, Russian and Uzbek (Latin script). You choose the language in the settings, and
  the system option follows the phone's language. City names are translated too, and city search
  understands all three spellings (Toshkent, Tashkent, Ташкент).
- **Themes:** automatic, "Light glass" and "Dark glass". The sky changes with the weather and time of day:
  rain, snow, lightning, stars. Animated icons, cards that fade in smoothly, a collapsing header
  and springy taps.
- **Widget** (Jetpack Glance) in three sizes: 2×2 shows the current weather, 4×2 adds 5 hours, 4×4 adds 5 days.
  Its glass background follows the light or dark system theme.

## Saving battery

| What | How |
|---|---|
| Background refresh | WorkManager every 30 min, 1 h or 3 h (1 h by default). Runs only with a network connection and when the battery is not low. Jobs are batched with others through JobScheduler. |
| Location | In the app: a recent cached point (up to 10 min old) or a single fix with `BALANCED_POWER` priority. In the background only the system cache is used, and GPS is not turned on. |
| Network | One forecast request (~30 KB, gzip) and one air quality request in parallel. The response is cached on disk, so the app and the widget open instantly and work offline. |
| Widget | Does not refresh by itself (`updatePeriodMillis=0`), it only displays the cache. Updates come from the background job. |
| Animations | Only the draw layer is redrawn, with no extra recomposition. Animations stop when the screen is not visible, and you can turn them off in the settings. |
| Size | Release APK ≈ 2.4 MB (R8 + resource shrinking). |

## Data

[Open-Meteo](https://open-meteo.com), free and without an API key. The `best_match` mode picks the most accurate
model for the location from ECMWF, DWD ICON and NOAA GFS. Wind speed is in m/s, and the time zone is that of
the forecast location.

<img src="docs/icons.png" width="200" alt="Weather icons" />

## Building

You need JDK 17+ and the Android SDK (platform 36).

```bash
./gradlew assembleRelease      # app/build/outputs/apk/release/app-release.apk
./gradlew testDebugUnitTest    # parsing a real API response, chances, city names
```

The release build is currently signed with the debug key so that the APK can be installed right away. Before
publishing to Google Play, add your own `signingConfig`.

## Project layout

```
app/src/main/java/uz/echo/weather/
├── data/     Open-Meteo client, models, cache, cities, location, settings (DataStore)
├── work/     WeatherSyncWorker: background refresh
├── widget/   Glance widget
└── ui/       Compose: screen, cards, day sheet, city picker, settings, glass theme, animations
```
