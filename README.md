# 📱 Pluxee App -- iOS Application

Official mobile application developed for **Pluxee**, deployed across
**6 countries**:\
🇨🇴 Colombia · 🇨🇱 Chile · 🇵🇪 Peru · 🇵🇦 Panama · 🇺🇾 Uruguay · 🇲🇽 Mexico

This app enables users to manage their Pluxee benefits, check balances,
access promotions, perform QR payments, manage cards, and more. Built
using the **VIPER architecture**, fully modular, secure, and
production‑ready.

------------------------------------------------------------------------

## ⭐️ Overview

Pluxee App is a financial application designed to deliver a secure,
fast, and reliable experience for users managing their Pluxee benefit
accounts.

Key capabilities include:

-   Full card management\
-   QR payments\
-   Dynamic OTP codes\
-   Balance transfers\
-   Store locator\
-   Deep integration with Firebase services

------------------------------------------------------------------------

## 🧩 Architecture & Design

-   **Architecture:** VIPER (View, Interactor, Presenter, Entity,
    Router)\
-   **UI:** Fully programmatic UIKit (no Storyboards)\
-   **Navigation:** Modular routing per feature\
-   **Internationalization:** Multi‑country support

------------------------------------------------------------------------

## 🔐 Security & Compliance

Bank‑level security standards implemented:

-   **OAuth2** authentication via secure WebView\
-   **TrustKit (SSL Pinning)** for strict certificate validation\
-   **OneTrust SDK** for privacy & consent compliance\
-   **Encrypted sensitive data** in transit and at rest\
-   **APNs Push Notifications** with secure token management

------------------------------------------------------------------------

## 🔥 Technologies & SDKs

-   UIKit (programmatic UI)\
-   VIPER Architecture\
-   Firebase Analytics\
-   Firebase Remote Config\
-   Firebase Crashlytics\
-   Firebase Cloud Messaging\
-   OneTrust SDK\
-   TrustKit SSL Pinning\
-   OAuth2 Authentication\
-   CoreLocation\
-   WebKit

------------------------------------------------------------------------

## 🚀 Main Features

### 🔑 Authentication

-   Secure login using OAuth2\
-   Dynamic OTP code validation

### 💳 Financial Management

-   Balance inquiries\
-   Transaction history\
-   Card management (activation, blocking, etc.)

### 🛍️ Benefits & Services

-   Promotions by category or location\
-   Store locator with interactive map

### 💸 Transactions

-   **QR payments**\
-   **Balance transfer** between users

### 🔔 Notifications

-   Push notification system for alerts, movement updates, and
    promotions\
-   Configurable per country and environment

------------------------------------------------------------------------

## 🌎 Countries Deployed

  Country       Status
  ------------- ------------
  🇨🇴 Colombia   Production
  🇨🇱 Chile      Production
  🇵🇪 Peru       Production
  🇵🇦 Panama     Production
  🇺🇾 Uruguay    Production
  🇲🇽 Mexico     Production

------------------------------------------------------------------------

## 🧪 Monitoring & Analytics

-   **Firebase Analytics** for real‑time metrics\
-   **Crashlytics** for crash reporting\
-   **Remote Config** for dynamic feature controls

------------------------------------------------------------------------

## 📦 Distribution

-   Managed via **App Store Connect**, multi‑country\
-   Configurable environments per deployment

------------------------------------------------------------------------

## 🏗️ Project Structure

    Pluxee/
    ├── Modules/            # VIPER modules per feature
    │   ├── Login/
    │   ├── Home/
    │   ├── Promotions/
    │   ├── QRPayment/
    │   ├── Balance/
    │   ├── Transfers/
    │   └── Stores/
    ├── Networking/         # OAuth2, API client, SSL pinning
    ├── Common/             # Shared components
    ├── Resources/          # Assets, localization
    └── Config/             # Multi-country settings, Remote Config

------------------------------------------------------------------------

## 📱 App Store (Colombia)

https://apps.apple.com/co/app/pluxee-colombia/id1621137101

------------------------------------------------------------------------

## 👨‍💻 Author

**iOS Developer -- VIPER & Financial Applications**\
GitHub: https://github.com/raysdl9012

------------------------------------------------------------------------

Developed with ❤️ to deliver secure and scalable financial experiences.
