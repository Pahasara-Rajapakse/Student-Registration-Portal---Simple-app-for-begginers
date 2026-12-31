# Registration App

Registration App is a cross-platform mobile application built with Expo, React Native, and Expo Router. It demonstrates a complete account-registration flow: collecting user details, validating form input, reviewing the entered information, and displaying a success confirmation.

The project was created for the **Mobile Application Development 04** lab and is suitable for Android, iOS, and web platforms.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Application Flow](#application-flow)
- [Screens](#screens)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Validation Rules](#validation-rules)
- [Navigation and Data Flow](#navigation-and-data-flow)
- [Available Scripts](#available-scripts)
- [Configuration](#configuration)
- [Development Notes](#development-notes)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Overview

The app uses a three-screen registration process:

1. **Registration:** The user enters a username, email address, phone number, password, and password confirmation.
2. **Review:** The app displays the entered information for confirmation or editing.
3. **Success:** The app confirms that the account has been created and greets the user by username.

No backend or database is currently connected. Submitted account data is passed between routes through Expo Router search parameters and is not permanently stored.

## Features

- Mobile-friendly registration form
- Controlled text inputs using React state
- Email and phone-specific keyboard types
- Secure password fields
- Required-field validation
- Password matching validation
- Registration-details review screen
- Back navigation for editing entered information
- Username passed to and displayed on the success screen
- Native React Native alerts for validation errors
- Android, iOS, and web support through Expo
- Expo Router file-based navigation
- TypeScript support
- React Compiler and typed-route configuration

## Application Flow

```text
Registration screen
        |
        | Enter and validate details
        v
Review screen
        |
        +-- Edit Info --> Registration screen
        |
        +-- Confirm & Submit
                |
                v
        Success screen
```

## Screens

### Registration Screen

The registration screen is implemented by [src/app/index.tsx](src/app/index.tsx).

It collects:

| Field | Keyboard | Security |
| --- | --- | --- |
| Username | Default | Visible |
| Email | Email address | Visible |
| Phone Number | Phone pad | Visible |
| Password | Default | Hidden |
| Confirm Password | Default | Hidden |

When **Review Details** is pressed, the app validates the form and navigates to the review route.

### Review Screen

The review screen is implemented by [src/app/review.tsx](src/app/review.tsx).

It displays the username, email, and phone number received from the registration screen. The screen provides two actions:

- **Edit Info:** Returns to the previous screen while preserving the entered state.
- **Confirm & Submit:** Navigates to the success screen with the username.

### Success Screen

The success screen is implemented by [src/app/success.tsx](src/app/success.tsx).

It reads the username from the route parameters and displays a personalized success message:

```text
Hello, <username>!
Your account has been successfully created.
```

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Expo 57 | React Native application tooling |
| React Native 0.86 | Cross-platform native UI |
| React 19 | Component and state management |
| Expo Router 57 | File-based routes and navigation |
| TypeScript 6 | Static application typing |
| React Native StyleSheet | Screen and component styling |
| npm | Dependency and script management |

## Project Structure

```text
RegistrationApp/
├── assets/                 # Application image and icon assets
├── src/
│   └── app/
│       ├── index.tsx       # Registration screen
│       ├── review.tsx      # Details review screen
│       └── success.tsx     # Registration success screen
├── app.json                # Expo configuration
├── package.json            # Dependencies and npm scripts
├── package-lock.json       # Locked dependency versions
├── tsconfig.json           # TypeScript configuration
└── README.md               # Project documentation
```

## Getting Started

### Prerequisites

Install the following tools:

- Node.js LTS
- npm
- Expo Go on a physical Android or iOS device, or
- An Android emulator or iOS simulator

Check your local tools:

```powershell
node --version
npm --version
```

### Installation

From the project directory:

```powershell
npm install
```

This installs the dependencies recorded in `package-lock.json`.

## Running the Application

Start the Expo development server:

```powershell
npm start
```

You can also run one of the platform-specific commands:

```powershell
npm run android
npm run ios
npm run web
```

When the development server starts:

- Scan the QR code with Expo Go to open the app on a physical device.
- Press `a` to launch an Android emulator.
- Press `i` to launch an iOS simulator on macOS.
- Press `w` to open the app in a web browser.

## Validation Rules

The registration screen applies the following checks before navigation:

1. **All fields are required**
   - Username
   - Email
   - Phone number
   - Password
   - Confirm password

2. **Passwords must match**
   - `password` must be exactly equal to `confirmPassword`.

3. **Validation feedback**
   - Missing fields show: `Please fill in all fields.`
   - Mismatched passwords show: `Passwords do not match.`

Current validation does not include email format validation, phone-number format validation, or password-strength requirements. These may be added in future versions.

## Navigation and Data Flow

Expo Router is the navigation system used by the app.

The registration screen navigates to the review screen with:

```typescript
router.push({
  pathname: '/review',
  params: { userName, email, phoneNumber },
});
```

The review screen retrieves the values with:

```typescript
const { userName, email, phoneNumber } = useLocalSearchParams();
```

After confirmation, the app navigates to:

```typescript
router.push({
  pathname: '/success',
  params: { userName },
});
```

Passwords are not sent to the review or success route. `router.back()` is used to return to the registration screen and preserve its existing React state.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run android` | Start Expo and open the Android app |
| `npm run ios` | Start Expo and open the iOS app |
| `npm run web` | Start Expo and open the web app |
| `npm run lint` | Run Expo lint checks |

## Configuration

The Expo application settings are stored in [app.json](app.json). Important settings include:

- Application name: `RegistrationApp`
- Expo slug: `RegistrationApp`
- Version: `1.0.0`
- Default orientation: portrait
- App scheme: `registrationapp`
- Expo Router plugin
- Splash-screen plugin
- Typed routes
- React Compiler

The app uses `src/app/` for routes. Expo Router maps each route file to an application route:

| File | Route |
| --- | --- |
| `src/app/index.tsx` | `/` |
| `src/app/review.tsx` | `/review` |
| `src/app/success.tsx` | `/success` |

## Development Notes

- Keep route files inside `src/app/`.
- Keep reusable components and utilities outside route files as the project grows.
- Use Expo Router APIs instead of React Navigation directly.
- Use `npx expo install <package>` for Expo-compatible native dependencies.
- Run lint and TypeScript checks before submitting changes.
- The app currently uses in-memory React state only.
- The success message does not verify with a server that an account was created.

## Troubleshooting

### Expo dependencies are incompatible

Install and verify Expo-compatible dependencies:

```powershell
npx expo install --fix
npx expo-doctor
```

### The Metro cache contains stale data

Restart Expo with a cleared cache:

```powershell
npx expo start --clear
```

### TypeScript errors

Run the type checker:

```powershell
npx tsc --noEmit
```

### Lint errors

Run the configured lint command:

```powershell
npm run lint
```

### Web support cannot use a native-only package

Use an Expo-compatible cross-platform package or add platform-specific implementations for native and web behavior.

## Future Improvements

- Add email and phone-number format validation
- Add password strength and minimum-length requirements
- Disable the submit action while processing
- Add loading, error, and network states
- Connect a backend API or authentication provider
- Store account data in a database
- Add persistent login state
- Add keyboard-aware scrolling and safe-area handling
- Improve accessibility with labels and accessible roles
- Add unit and integration tests
- Add custom branding and app icons
- Use a reusable form component and validation schema

## Author

**Pahasara Rajapakse**

Repository: [Pahasara-Rajapakse/Mobile-Application-Development](https://github.com/Pahasara-Rajapakse/Mobile-Application-Development)