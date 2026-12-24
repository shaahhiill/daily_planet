# Daily Planet

A news and weather app built with Flutter, with a small Node.js API in front of the news and weather providers and Firebase for accounts and saved articles. Android is the main target.

## Features

- Top headlines, category browsing and keyword search
- Local weather and forecast based on the device's location
- Email accounts, with saved articles stored per user
- Text-to-speech for articles, and sharing to other apps
- Offline fallback: bundled articles are shown when the API can't be reached

## How it works

```
Flutter app ──> Node.js/Express API (Vercel) ──> NewsAPI, OpenWeatherMap
     │
     └────────> Firebase Authentication, Cloud Firestore
```

- **The API keeps provider keys off the device.** The app calls the Express API, which adds the keys on the server.
- **News responses are cached in memory for 10 minutes** to stay within the provider's rate limits.
- **Saved articles** live in Firestore under `users/{uid}/savedArticles`.
- **State management** uses Riverpod providers in `lib/providers`.

## Project structure

| Path | Contents |
| --- | --- |
| `lib/screens` | App screens |
| `lib/providers` | Riverpod state: auth, news, saved articles, weather, theme, connectivity |
| `lib/services` | API clients for news and weather |
| `lib/models` | Article and weather models |
| `backend/api/index.js` | Express API: `/api/news`, `/api/weather`, `/api/forecast` |

## Running it locally

You need the Flutter SDK (Dart 3.5 or later), Node.js 18 or later, and API keys from [NewsAPI](https://newsapi.org) and [OpenWeatherMap](https://openweathermap.org/api).

**Backend**

```bash
cd backend
npm install
cp .env.example .env   # add your own keys
npm run dev            # http://localhost:3000
```

**App**

```bash
flutter pub get
flutter run
```

The app uses the hosted API by default. To use your local one, change the base URL in `lib/services/news_service.dart` and `lib/services/weather_service.dart`. To use your own Firebase project, run `flutterfire configure`.

## Built with

Flutter, Dart, Riverpod, Node.js, Express, Firebase Authentication, Cloud Firestore, Vercel
