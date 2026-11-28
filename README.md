# FindMyCar

An Android app that helps you remember where you parked. Tap **I'm parked here** to pin your car's exact location on the map—your spot stays saved locally and reloads automatically the next time you open the app.

## Features

- Live GPS tracking on an interactive map powered by `FusedLocationProviderClient` (`PRIORITY_HIGH_ACCURACY`)
- **I'm parked here** action button to drop or update your car marker
- Accuracy feedback via a toast showing estimated precision in meters and a translucent accuracy circle around the pin
- Automatic 3-second retry if the initial GPS fix has an accuracy worse than 25 m
- Runtime location permission handling with a rationale prompt guiding users to enable **Precise** location
- Persistent local storage using `SharedPreferences` so your saved parking coordinates and accuracy survive app restarts

> [!NOTE]
> GPS accuracy varies depending on your surroundings. Outdoors with a clear sky, accuracy is typically 3–10 m; indoors or on Wi-Fi/cellular networks alone, it may be wider. Make sure **Precise** location is enabled for best results.

## Screenshots

<p align="center">
  <img src="screenshots/56e11748-b4a0-4334-9649-b51dd1c10428.jpg" width="30%" alt="Car marker on the map with an accuracy toast" />
  <img src="screenshots/908d193d-a778-4282-bd86-028da3796ebf.jpg" width="30%" alt="Zoomed-out map showing the parked spot" />
  <img src="screenshots/ec4a415b-fc9a-46ac-abda-e31f99be4869.jpg" width="30%" alt="Car marker on a street map" />
</p>

## How It Works

1. On startup, the app checks and requests location permissions, then centers the map on your current position.
2. `MyLocationNewOverlay` displays your live blue location indicator while a custom `Marker` renders your parked car icon.
3. Tapping **I'm parked here** fetches a high-accuracy fix and saves the latitude, longitude, and accuracy radius to `getPreferences(MODE_PRIVATE)`.
4. During `onCreate`, the saved coordinates are read back and restored onto the map automatically.

## Map Tiles & Attribution

FindMyCar uses [osmdroid](https://github.com/osmdroid/osmdroid) paired with Esri World Street Map raster tiles. Map tile data is © Esri, HERE, Garmin, USGS, and © OpenStreetMap contributors, as noted in the attribution bar at the bottom of the map view.

> [!NOTE]
> Instead of requiring a Google Cloud billing account for the Google Maps SDK, this implementation uses osmdroid with Esri tiles to deliver full interactive map functionality with zero API key setup. An active internet connection is required to load map tiles.

## Requirements

- Android Studio (Android Gradle Plugin 9.4.1, Kotlin 2.2.10)
- JDK 25
- Android device or emulator running API 33+ with Google Play Services

## Build & Run

Open the project in Android Studio, let Gradle sync, and run the `app` configuration—or build the debug APK directly from PowerShell:

```powershell
.\gradlew.bat :app:assembleDebug
