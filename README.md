![](https://img.shields.io/badge/build-1.0.0+1-brightgreen)

<br />
<div align="center">
  <img alt='logo_design' src='screen_shots/admin_app/cover.jpg'/>
   <br></br>
   <a href='https://play.google.com/store/apps/details?id=najeeb.aslan.wedding_hall_booking_client&pcampaignid=web_share'>
  
  <h2 align="center">🩸 Blood Donation App</h2>
  <p align="center">
    A modern blood bank app designed to make blood donation and donor search easy and fast, with multi-language support and a great user experience.
  </p>
</div>

---

## 🧩 Overview

The **Blood Donation App** is composed of two feature-rich Flutter applications:

1. **User App** – For finding blood donors, submitting requests, receiving notifications, and viewing information.
2. **Admin App** – For managing donors, editing details, and responding to urgent cases efficiently.

Both applications are optimized for ease of use, multilingual access, and secure communication.

---

## 📦 Apps Included

### 👤 1. Users App

#### 🔎 Description

Is an innovative platform for managing and organizing blood donation operations. It allows users to search for donors, request donations, communicate quickly, and view available blood types and information. The app focuses on simplicity, security, and ease of use.

#### 📸 Screenshots


<table>
  <tr>
    <td><img src="screen_shots/user_app/splash.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/home.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/person_details.jpg" width="100%"/></td>
  </tr>
   <tr>
    <td><img src="screen_shots/user_app/searsh.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/setting.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/notifiction.jpg" width="100%"/></td>
  </tr>
     <tr>
    <td><img src="screen_shots/user_app/add_volunter.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/benefit.jpg" width="100%"/></td>
    <td><img src="screen_shots/user_app/compatibility.jpg" width="100%"/></td>
  </tr>
    <tr>
    <td><img src="screen_shots/user_app/about.jpg" width="100%"/></td>
  </tr>
</table>

#### ✨ Features

- 🔍 **Search for blood donors by type and location**
- 📝 **Easily add blood donation requests**
- 📢 **Instant notifications for new donors or requests**
- 🌐 **Multi-language support (Arabic & English)**
- 🩸 **Display blood types and information**
- 🗺️ **Geolocation for donors**
- 📱 **Modern and easy-to-use interface**
- 🔒 **Secure login with Firebase**
- 💬 **Share requests via WhatsApp and social media**
- 🌓 **Dark and light mode support**

#### 📁 Folder Structure


```
├── android
├── assets
├── ios
├── lib
├── main.dart
├── core
│   ├── components
│   ├── utils
├── features
│   ├─── home feature
│   ├─── benefits feature
│   ├─── setting feature
│   ├─── splash feature
│   ├─── notifications feature
├── firebase_options
└── app.dart
```


---

### 🏛️ 2. Admin App

#### 🔎 Description

Is an innovative platform for managing blood donation operations. It allows representatives to add, delete, and modify donor information quickly and efficiently, as well as manage requests and communicate with donors effectively.

#### 📸 Screenshots

<table>
  <tr>
    <td><img src="screen_shots/admin_app/spash.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/login.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/home.jpg" width="100%"/></td>
  </tr>
   <tr>
    <td><img src="screen_shots/admin_app/person_details.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/add_volunter.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/edite_volunter.jpg" width="100%"/></td>
  </tr>
     <tr>
    <td><img src="screen_shots/admin_app/setting.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/notification.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/add_notifiction.jpg" width="100%"/></td>
  </tr>
    <tr>
    <td><img src="screen_shots/admin_app/accept_volunter.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/searsh.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/compatibilitycompatibility.jpg" width="100%"/></td>
  </tr>
     <tr>
    <td><img src="screen_shots/admin_app/benefit.jpg" width="100%"/></td>
    <td><img src="screen_shots/admin_app/about.jpg" width="100%"/></td>
  </tr>
</table>

#### ✨ Features

- 🔍 **Search for blood donors by type and location**
- 📝 **Easily add blood donation requests**
- 📢 **Instant notifications for new donors or requests**
- 🌐 **Multi-language support (Arabic & English)**
- 🩸 **Display blood types and information**
- 🗺️ **Geolocation for donors**
- 📱 **Modern and easy-to-use interface**
- 🔒 **Secure login with Firebase**
- 💬 **Share requests via WhatsApp and social media**
- 🌓 **Dark and light mode support**

#### 📁 Folder Structure

```
├── android
├── assets
├── ios
├── lib
├── main.dart
├── core
│   ├── components
│   ├── utils
├── features
│   ├─── login feature
│   ├─── home feature
│   ├─── benefits feature
│   ├─── setting feature
│   ├─── splash feature
│   ├─── notifications feature
├── firebase_options
└── app.dart
```

---

## 🧰 Tech Stack

- **Flutter (Dart)**
- **Firebase** – Authentication, Messaging, Firestore, Storage
- **State Management** – BLoC / Cubit
- **Maps & Location** – Geolocator, Google Maps
- **Local Storage** – Hive, Shared Preferences
- **Network** – Dio
- **Custom UI Components** – Modular and reusable

---

## 🛠️ Tech Stack
- **Flutter** (Dart)
- **Firebase** (Auth, Firestore, Messaging)
- **Localizations** (Multi-language support)
- **Custom UI Components**

---

## 📚 Key Libraries
- flutter_bloc
- firebase_core, firebase_messaging, cloud_firestore, firebase_auth
- intl, shared_preferences, shared_plus
- flutter_local_notifications, permission_handler, fluttertoast


---


## 📩 Contact & Credits

<div align="center">
  <a href='https://play.google.com/store/apps/details?id=com.zaid.mathbah_app'>
    <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" width="150" alt="Download on Google Play">
  </a>
</div>

For inquiries or support, please contact zaidmhdi33@gmail.com.

© 2025 Milk Unit Management System. All rights reserved.
