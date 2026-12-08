<div align="center">
  <img src="assets/icon.png" width="80" height="80" alt="MealQuest icon">
  <h1>MealQuest</h1>
  <p>An Android recipe browser built with Expo. Search TheMealDB, open recipes for ingredient lists and cooking steps, and save ideas on your device.</p>
  <p>
    <a href="#building-an-android-apk"><img src="https://img.shields.io/badge/Android_Build-168A63?style=for-the-badge&amp;logo=android&amp;logoColor=white" alt="Android Build"></a>
    <a href="#getting-started"><img src="https://img.shields.io/badge/Getting_Started-334155?style=for-the-badge" alt="Getting Started"></a>
    <a href="App.tsx"><img src="https://img.shields.io/badge/App_Source-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="App Source"></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Expo_SDK_54-000020?style=for-the-badge&amp;logo=expo&amp;logoColor=white" alt="Expo SDK 54">
    <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React Native">
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/Firebase_Auth-C46A05?style=for-the-badge&amp;logo=firebase&amp;logoColor=white" alt="Firebase Auth">
  </p>
</div>

---

## Features

- Search [TheMealDB](https://www.themealdb.com/) by recipe name, or use the random meal option.
- Open a recipe to see its ingredients and step-by-step cooking instructions.
- Save favorites from the recipe list and open Recipes, Favorites, or Profile from the drawer.
- Sign in with email and password or as a guest through Firebase. Google sign-in is wired up in the UI but needs your own OAuth client configuration.
- First-launch onboarding and a dark interface with custom Android icons and splash art.

## Tech Stack

React Native with Expo SDK 54 runs the app. React Navigation handles the native stack and drawer, TheMealDB provides recipes, Firebase Authentication manages sign-in, and AsyncStorage stores local preferences.

## Getting Started

Use Node.js 20.19.4 or newer, and a client or emulator compatible with Expo SDK 54.

```bash
git clone https://github.com/BlxrryFxce17/MealQuest.git
cd MealQuest
```

The checked-in manifest contains an invalid dependency named `undefined`. In your local clone, remove that entry before installing; `expo-auth-session` is already declared and provides the Google import.

```bash
npm pkg delete dependencies.undefined
npm install
```

For a separate development project, use your Firebase Web SDK config in [`src/firebaseConfig.ts`](src/firebaseConfig.ts), enable **Email/Password** and **Anonymous** in Firebase Authentication, and keep any service-account keys out of the repository. To enable Google sign-in, also enable it in Firebase, configure the OAuth client and redirect URI for your app, and replace the placeholder client ID in [`LoginScreen.tsx`](src/screens/LoginScreen.tsx).

```bash
npx expo start
```

Open the development server from a compatible Expo client or an Android emulator.

## Building an Android APK

The previous hosted APK is no longer available. The `preview` profile in [`eas.json`](eas.json) builds an APK; the `production` profile builds an Android App Bundle. To build from a fork, use your own Expo project and link its settings first.

```bash
npx eas-cli build -p android --profile preview
```

## Project Structure

- [`App.tsx`](App.tsx): navigation and first-launch routing.
- [`src/screens/`](src/screens/): recipe browser, recipe detail, favorites, profile, login, and onboarding.
- [`app.json`](app.json): native app name, scheme, icon and splash assets.
- [`eas.json`](eas.json): Android build profiles.

## Current Limitations

Favorites are stored only on the device. The recipe list saves under a user-scoped key while the separate Favorites screen reads a legacy key, so recently saved items may not appear there. First-launch onboarding is remembered locally. No verified browser demo is available.
