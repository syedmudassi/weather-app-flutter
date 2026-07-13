# Weather App

A modern **Weather App** built using **Flutter** and **Dart** that provides real-time weather information using a live **Weather API**. Users can search for any city around the world to view current weather conditions, temperature, humidity, wind speed, and other weather details through a clean and professional user interface.

---

## Features

* Search weather by city name
* Real-time weather updates
* Current temperature
* Weather condition and description
* Humidity information
* Wind speed display
* Dynamic weather icons
* Beautiful and modern user interface
* Responsive design
* Cross-platform support (Android & iOS)

---

## Technologies Used

* Flutter
* Dart
* HTTP Package
* Weather API
* JSON Parsing

---

## Project Structure

```text
weather-app-flutter/
│
├── android/
├── ios/
├── lib/
│   ├── models/
│   │   └── weather_model.dart
│   │
│   ├── services/
│   │   └── weather_service.dart
│   │
│   ├── screens/
│   │   ├── home_screen.dart
│   │   └── weather_screen.dart
│   │
│   ├── widgets/
│   │   ├── weather_card.dart
│   │   ├── search_bar.dart
│   │   └── weather_info.dart
│   │
│   └── main.dart
│
├── assets/
│   ├── images/
│   └── icons/
│
├── screenshots/
│   ├── city-search.png
│   ├── weather-result.png
│
├── pubspec.yaml
├── README.md
└── .gitignore
```

---

## Screenshots

### Search Weather

![City Search](screenshots/city-search.png)

### Weather Result

![Weather Result](screenshots/weather-result.png)


---

## Getting Started

1. Clone the repository

```bash
git clone https://github.com/yourusername/weather-app-flutter.git
```

2. Navigate to the project folder.

3. Install dependencies:

```bash
flutter pub get
```

4. Run the application:

```bash
flutter run
```

---

## API

This project uses a live **Weather API** to retrieve real-time weather information, including temperature, weather conditions, humidity, wind speed, and related weather details.

---

## Learning Objectives

This project helped me improve my understanding of:

* Flutter application architecture
* REST API integration
* HTTP requests
* JSON parsing
* Asynchronous programming (`async`/`await`)
* Future handling
* Stateful widgets
* User input handling
* Responsive UI development
* Material Design principles
* Error handling for API requests

---

## Future Improvements

* Current location weather using GPS
* 7-day weather forecast
* Hourly weather forecast
* Weather alerts and notifications
* Air quality information
* Dark and light theme support
* Save favorite cities
* Offline weather caching

---

## Author

**Mudassir Hussain**

Junior Flutter & Web Developer
