DENGUECAST CAPACITOR ANDROID BUILD

Repository layout expected:
- index.html
- india_districts.geojson
- data/state_map_data.csv
- data/district_map_data.csv
- package.json
- capacitor.config.json
- .github/workflows/android.yml
- optional: manifest.json, service-worker.js, icons/

The GitHub Actions workflow copies the web app and its data files into www/, generates the Android project with Capacitor, builds a DEBUG APK, and uploads it as an Actions artifact.

SETUP
1. Upload the updated index.html, package.json, capacitor.config.json, india_districts.geojson, your complete data/ folder, and any manifest/service-worker/icons files to the root of your GitHub repository.
2. Create the folder .github/workflows and upload android.yml inside it. The exact path must be .github/workflows/android.yml.
3. Push to the main branch, or open GitHub > Actions > Build DengueCast Android APK > Run workflow.
4. Open the completed workflow run, scroll to Artifacts, and download DengueCast-debug-apk. Extract the ZIP to get app-debug.apk.

IMPORTANT
- The workflow expects india_districts.geojson and both CSV files at the paths shown above. Keep their names and folder structure unchanged.
- The current New Cases page lists reports saved in this browser's localStorage. These reports are not synced to other devices or users. A shared multi-user case registry needs a backend/Firestore collection and security rules.
- The APK produced here is a debug APK for testing/sideloading, not a Play Store signed release.
- Open-Meteo and the external Leaflet/Chart.js/Firebase CDN scripts need an internet connection.
