# AgriConnect

AgriConnect is a Flutter prototype that brings crop trading and farm decision-support tools into one app. Farmers and buyers can explore a produce marketplace, try crop recommendations and price estimates, and use Gemini-assisted tools for farming questions and crop images.

## Features and current status

| Area | What the app implements |
| --- | --- |
| Crop marketplace | Browse and filter sample crop listings, view produce details, save favorites, create a listing, and walk through a demo order flow. The main marketplace uses in-memory state. |
| Farm dashboard | View sample mandi prices, weather, and crop activity in one place. |
| Crop recommendations | Enter soil type and season to get a recommendation from a rule-based lookup. |
| Price estimator | Estimate a price per quintal from crop, month, and season. The calculation uses fixed baselines, multipliers, and random variation. The displayed confidence figure is a demo value. |
| AI chat and crop image analysis | Ask farming questions or select a crop photo from the camera or gallery. With a configured Gemini key, the app sends the request to Gemini. A missing key or API failure triggers a sample response. |
| Map and reports | View an OpenStreetMap-based map with device location support and export a farm activity summary as a PDF. |
| Accounts and cloud data | Firebase Authentication supports email and password. Cloud Firestore services cover profiles, listings, orders, favorites, and reviews. The app also includes a demo login path. |

English and Hindi strings are available for parts of the interface.

## Architecture

- [`lib/main.dart`](lib/main.dart) initializes Firebase and starts the Flutter app.
- [`lib/screens/`](lib/screens/) contains the dashboard, marketplace, AI tools, and account screens.
- [`lib/services/app_state.dart`](lib/services/app_state.dart) holds demo data and in-memory state for core screens.
- [`lib/services/firestore_service.dart`](lib/services/firestore_service.dart) wraps Firestore queries and writes.
- [`lib/services/gemini_service.dart`](lib/services/gemini_service.dart) handles Gemini text and image requests and sample responses.

The app uses **Flutter and Dart**, **Firebase Authentication and Cloud Firestore**, **Google Gemini**, **flutter_map and Geolocator**, and **pdf and printing**.

## Run locally

Use a Flutter SDK that includes Dart 3.11 or a compatible later version within Dart 3.x. The checked-in Firebase options cover Android and Web.

```bash
git clone https://github.com/harshitmishra1039-coder/agri-connect.git
cd agri-connect
flutter pub get
flutter run -d chrome
```

For Android, start an emulator or connect a device, then select it with `flutter run -d <device-id>`. To use your own Firebase project, configure the Android or Web app with FlutterFire and enable Email/Password authentication and Cloud Firestore. The configured Firebase project and its rules determine which cloud features are accessible.

For local Gemini testing, define `GEMINI_API_KEY` at launch.

```bash
flutter run -d chrome --dart-define=GEMINI_API_KEY=YOUR_LOCAL_KEY
```

Use a local testing key for this command. A public deployment should send Gemini requests through a backend that holds the key server-side.

## What the prototype demonstrates

AgriConnect combines a sample marketplace with several ways to explore farm decisions. Its market and weather displays use sample data, price estimation is heuristic, and crop photo analysis uses Gemini or a sample response. Real market feeds, evaluated prediction models, and verified crop diagnosis would require additional development.
