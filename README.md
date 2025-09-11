# 🧴 Skin Care – Smart AI Skincare Companion

An **AI-powered Flutter application** that analyzes skin, recommends products, and manages personalized skincare routines.
Built with **Firebase services, AI integrations, and bilingual support (Arabic/English)** to bring smart skincare guidance to everyone.

---

## 🚀 Features

### 🔐 User Authentication

* Email/password sign-in and sign-up via **Firebase Auth**
* Password reset and secure session handling

### 🧭 Onboarding Quiz

* Quick questionnaire to capture **skin type, climate, allergies, and routines**
* Stores preferences in **Firestore** for tailored recommendations

### 🤳 AI Skin Analysis

* Snap a photo and upload to a **Python backend** for skin type & concern detection
* Receive **AI-powered product suggestions** based on your skin profile

### ⚗️ Product Conflict Checker

* Compare two skincare products using **ChatGPT**
* Choose **Arabic or English** and get friendly, concise advice on potential conflicts

### 👤 Profile Management

* View and edit personal data & skincare preferences
* Update routines, allergies, and sunscreen usage anytime

### 🔔 Notifications

* Push notifications with **Firebase Cloud Messaging (FCM)**
* Local reminders and alerts using **`awesome_notifications`**

### 🌐 Localization

* Full **Arabic and English support** for a personalized experience

### 📷 Media Handling

* Image capture and gallery selection with `image_picker`
* File uploads to backend endpoints for analysis and recommendations

---

## 🧠 Applied Concepts & Patterns

### ✅ Layered Architecture

* Clear separation into **Data**, **Core**, and **Features**
* Repository pattern for Firestore interactions

### 🔄 Service-Oriented Design

* Modular services for **Auth, App Config, Notifications, Permissions**
* Reusable components and utilities

### 🛡 Error & Logging

* Centralized error handling
* Structured logging with `logger` for development & production

### 🌍 Environment Configuration

* `flutter_dotenv` for dev/prod setups
* Custom **Material 3 theming** with `google_fonts`

### 🧪 Testing

* Basic widget tests using `flutter_test`

---

## 🧰 Tech Stack

| Layer / Feature     | Tech / Library                                              |
| ------------------- | ----------------------------------------------------------- |
| **UI**              | Flutter + Material 3                                        |
| **Auth & Data**     | Firebase Auth, Cloud Firestore, Realtime Database           |
| **Notifications**   | Firebase Messaging, awesome\_notifications                  |
| **AI & Networking** | HTTP, backend AI endpoints, OpenAI ChatGPT                  |
| **State & Storage** | Shared Preferences, simple setState management              |
| **Media & Files**   | image\_picker, file uploads                                 |
| **Utilities**       | flutter\_dotenv, logger, permission\_handler, google\_fonts |

---

## 📸 UI Snapshots

* Onboarding Quiz
* Home Dashboard
* AI Product Recommendations
* Profile Management

> 🖼️ Images available under `/assets/images/` or during app previews

---

## 💡 Why This Project?

The **Skin Care** app delivers **smart, personalized skincare** by combining:

* AI-powered skin analysis and product advice
* Cloud-synced user profiles
* Real-time notifications and reminders
* Multilingual support for broader accessibility

It showcases how **Flutter + Firebase + AI** can offer a **sleek, intelligence-driven skincare experience**.

---

## 📬 Contact

**Got feedback or want to collaborate? Let’s connect:**

* 📧 Email: [adham.elkhatib99@gmail.com](mailto:adham.elkhatib99@gmail.com)
* 💼 LinkedIn: [Adham Mostafa](https://www.linkedin.com/in/adham-mostafa/)
* 💻 GitHub: [adham-elkhatib](https://github.com/adham-elkhatib)
