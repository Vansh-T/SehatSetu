# SehatApp

SehatApp is a React Native mobile application built with Expo. It features a structured navigation flow, including authentication and a main app interface, utilizing React Navigation.

## Features

- **Authentication Flow:** Dedicated screens for user login and registration.
- **Main App Navigation:** Seamless navigation post-login, including tab and stack navigators.
- **State Management:** Context API for global state management.
- **Cross-Platform:** Runs on both iOS and Android using a single codebase.

## Prerequisites

Before you begin, ensure you have met the following requirements:

- Node.js (v18 or newer recommended)
- npm or yarn
- Expo CLI (`npm install -g expo-cli` or use `npx expo`)
- Expo Go app on your physical device OR an iOS Simulator/Android Emulator set up on your machine.

## Installation

1. Clone the repository or navigate to the project directory:
   ```bash
   cd SehatApp
   ```

2. Install the dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

## Running the App

To start the development server, run the following command:

```bash
npx expo start
```

This will start the Metro bundler and open the Expo developer tools in your default web browser. From there, you can:

- **Run on a physical device:** Scan the QR code using the Expo Go app (available on iOS and Android).
- **Run on iOS Simulator:** Press `i` in the terminal (requires Xcode installed).
- **Run on Android Emulator:** Press `a` in the terminal (requires Android Studio installed).
- **Run on Web:** Press `w` in the terminal to open the app in a web browser.

## Project Structure

The project follows a modular structure organized within the `src` directory:

```
SehatApp/
├── assets/          # Static assets like images and fonts
├── src/
│   ├── components/  # Reusable UI components
│   ├── context/     # Global state management (e.g., AppContext)
│   ├── navigation/  # React Navigation setup (AuthNavigator, MainNavigator)
│   ├── screens/     # Application screens (Login, Home, Profile, etc.)
│   └── theme/       # Design system, colors, typography
├── App.js           # Entry point of the application
├── app.json         # Expo configuration
└── package.json     # Project metadata and dependencies
```

## Dependencies

Key libraries used in this project:
- `expo`
- `react-native`
- `@react-navigation/native`
- `@react-navigation/stack`
- `@react-navigation/bottom-tabs`
- `@react-native-async-storage/async-storage`

## Building for Production

To build the app for production (app stores), refer to the official [Expo EAS Build Documentation](https://docs.expo.dev/build/introduction/).
