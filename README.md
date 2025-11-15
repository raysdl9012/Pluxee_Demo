# Pluxee Colombia – iOS Application

![iOS](https://img.shields.io/badge/iOS-UIKit-blue)
![Architecture](https://img.shields.io/badge/Architecture-VIPER-purple)
![Firebase](https://img.shields.io/badge/Firebase-Analytics%20%7C%20Crashlytics-orange?logo=firebase)
![RemoteConfig](https://img.shields.io/badge/Firebase-Remote%20Config-orange?logo=firebase)
![Security](https://img.shields.io/badge/Security-TrustKit%20SSL%20Pinning-green)
![Notifications](https://img.shields.io/badge/Push-APNs-lightgrey)
![Release](https://img.shields.io/badge/Production-Live-success)

Official Pluxee Colombia mobile application for iOS. This app enables users to access and manage their benefits through a robust, secure, and scalable development architecture. It is currently available in production on the App Store and serves thousands of active users.

---

## 📌 Overview

The Pluxee Colombia app is a fully native iOS application built entirely with **UIKit** and structured using the **VIPER architecture** to ensure scalability, separation of concerns, and testability. It integrates advanced mobile capabilities such as:

* Secure authentication via **OAuth2** in a WebView
* Push notifications delivered through APNs
* Real-time configuration and rollout control via **Firebase Remote Config**
* Stability monitoring with **Firebase Crashlytics**
* Behavioral analytics with **Firebase Analytics**
* Privacy compliance using **OneTrust**
* Enhanced security through **TrustKit SSL Pinning**

---

## 🚀 Key Features

### 🔐 **Authentication**

* OAuth2 login flow via secure WebView integration
* SSL pinning with TrustKit for enhanced transport-layer security
* Universal Links support for seamless navigation

### 💳 **Balance & Card Management**

* View card balances
* Check transaction history
* Manage multiple benefit cards

### 🛒 **Promotions & Stores**

* Browse and filter available promotions
* Search partner stores by category or location
* View store details and map integrations

### 💸 **Payments & Transfers**

* **QR Code Payments**: Generate and process QR-based payment flows
* **Dynamic Key (Clave Dinámica)**: High-security OTP generation
* **Balance Transfer** between eligible accounts

### 🔔 **Push Notifications**

* Real-time alerts for promotions, security events, and transactions
* Fully integrated with Firebase & APNs

### ⚙️ **Remote Configuration & Analytics**

* Feature rollout controlled by Firebase Remote Config
* In-depth usage tracking through Firebase Analytics
* Crash tracking and health monitoring via Crashlytics

---

## 🏗 Architecture

The application is built using the **VIPER (View, Interactor, Presenter, Entity, Router)** architecture pattern. This structure provides:

* Clear separation of responsibilities
* High modularity and maintainability
* Improved unit testing capabilities
* Reusable components across modules

All UI is built **programmatically** using UIKit, without Storyboards.

---

## 🔧 Technologies & Frameworks

* **UIKit** – Fully programmatic interface
* **VIPER Architecture**
* **Firebase Analytics**
* **Firebase Crashlytics**
* **Firebase Remote Config**
* **Universal Links**
* **OneTrust SDK** – Privacy & cookie management
* **TrustKit** – SSL pinning implementation
* **OAuth2** via WebView authentication flow
* **APNs** push notifications

---

## 📱 App Store

Pluxee Colombia is available on the App Store:

> (Add App Store badge or link if required)

---

## 📁 Project Structure (High-Level)

```
PluxeeApp/
├── Modules/
│   ├── Login/
│   ├── Promotions/
│   ├── Stores/
│   ├── Cards/
│   ├── Transfers/
│   └── QRPayment/
│
├── Networking/
├── Security/           # TrustKit configuration
├── Analytics/          # Firebase analytics events
├── RemoteConfig/
├── Common/
└── AppDelegate.swift
```

---

## 🛡 Security Highlights

* SSL Pinning with **TrustKit**
* Strong OAuth2 token flow
* On-device encryption for sensitive data
* Deep linking validation & domain association
* Session timeout and logout policies

---

## 📈 Production-Ready Stability

* Live in production and maintained actively
* Remote-configurable feature flags
* Monitored continuously with Crashlytics dashboards

---

## 👨‍💻 Author

**iOS Developer**
GitHub: [@raysdl9012](https://github.com/raysdl9012)

---

## 📄 License

Internal application. All rights reserved by Pluxee Colombia.

Developed with ❤️ to showcase iOS development services.
