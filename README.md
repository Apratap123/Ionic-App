# Ionic AEPS Dashboard App

This is a cross-platform mobile application built with the Ionic Framework and Capacitor. The primary goal of this project is to create a modern, responsive dashboard UI based on a specific Adobe XD design and prepare the application for native SDK integration (specifically the PaySprint AEPS SDK).

## What I Have Done
- **Project Initialization**: Bootstrapped a new Ionic Angular mobile application integrated with Capacitor for native Android deployment.
- **Dashboard UI Implementation**: Developed a pixel-perfect dashboard screen matching the reference XD design. Features include:
  - Custom branded header (`CØDEGENIË`) with a hamburger menu layout.
  - Interactive top and bottom promotional banners with gradient styling.
  - A comprehensive "Services" grid displaying options like Bill Pay, Money Transfer, UPI, DMT, and AEPS.
  - Click events bound to specific services (e.g., AEPS button logs the action, ready to trigger the native SDK).
  - Quick action lists for Transaction Queries, Complaints, and Offers.
  - A custom sticky bottom navigation bar featuring a floating QR code scanner button.
- **Styling**: Hand-crafted SCSS to ensure the app is visually appealing and remains consistent regardless of the device's system theme (e.g., forcing a light header to prevent UI breaks in dark mode).
- **Clean Codebase**: Maintained a clean, production-ready codebase without placeholder comments or unnecessary AI-generated artifacts.

## Technologies Used
- **Frontend Framework**: Ionic Framework (UI components)
- **JavaScript Framework**: Angular & TypeScript (Logic and routing)
- **Styling**: SCSS (CSS Preprocessor)
- **Native Runtime**: Capacitor (Bridges web code to native Android/iOS without using Cordova)
- **Version Control**: Git & GitHub

## Next Steps
- Obtain the native `.aar` Android SDK file for AEPS.
- Write a custom Capacitor Plugin to bridge the Ionic Angular app with the native Android SDK.
- Fire the SDK via the established `onAepsClick()` function.
- Build the final `.apk` file for testing.

## How to Run Locally
1. Run `npm install` to install dependencies.
2. Run `ionic serve` to view the app in the browser.
3. To sync with Android, run `npx cap sync android` and open the project in Android Studio.
