# 🏏 CrickMate

**CrickMate** is a location-based social platform designed for cricket lovers. Whether you're playing **gully cricket**, **tennis-ball**, **stumper-ball**, **cork-ball**, or **professional leather-ball cricket**, CrickMate helps you instantly find teammates, opponent teams, and nearby matches.

The goal of CrickMate is simple: **"Never cancel a cricket match because of missing players."**

---

## 🌟 Features

### 👥 Find Teammates

* Create a request when your team is short of players.
* Nearby players can discover and join your match.
* Filter by ball type, skill level, and distance.

### ⚔️ Find Opponent Teams

* Teams can post challenges looking for an opponent.
* View available teams nearby and send match requests.

### 📍 Live Cricket Map

* Interactive Google Maps integration.
* View nearby matches, teams looking for players, and active cricket grounds.
* Optional privacy mode to hide or approximate your location.

### 🏏 Multiple Cricket Categories

Support for different cricket formats:

* Tennis Ball Cricket
* Stumper Ball Cricket
* Cork Ball Cricket
* Professional Leather Ball Cricket

And different match types:

* Gully Cricket
* Box Cricket
* Turf Cricket
* Academy / Professional Cricket

### 🏆 Team Profiles & Leaderboards

* Create and manage your own cricket team.
* Team statistics, logos, and home grounds.
* Leaderboards for:

  * Most Wins
  * Most Active Teams
  * Top Players
  * Highest Win Rate
  * Monthly Champions

### 🔐 Secure & Verified Match System

To reduce fake matches and spam:

* Firebase Phone OTP Authentication.
* Verified team badges.
* QR Code match check-in for both captains.
* GPS-based attendance verification.
* Community reporting system for fake users or fake matches.

### 🗺️ Cricket Ground Directory

* Explore local cricket grounds.
* View ratings, photos, and facilities.
* Add and review new grounds.

### 🔔 Smart Notifications

* Nearby team needs players.
* Opponent challenge accepted.
* Match starts soon.
* New player joined your team.

### 🎖️ Achievements & Gamification

Unlock badges and milestones:

* Weekend Warrior
* Sixer King
* Yorker Specialist
* Reliable Captain
* Century Club
* 50 Match Veteran

---

## 🚀 Motivation

Every cricket player has faced these problems:

* ❌ Not enough players to start a match.
* ❌ Unable to find an opponent team.
* ❌ Last-minute cancellations.
* ❌ No easy way to discover cricket happening nearby.

**CrickMate solves these problems by connecting local cricket communities through a simple, secure, and interactive platform.**

---

## 🏗️ System Architecture

```
                +----------------------+
                |     React / Next.js  |
                |   Frontend (UI/UX)   |
                +----------+-----------+
                           |
                           |
                +----------v-----------+
                | Firebase Authentication |
                |   (Phone OTP Login)    |
                +----------+-----------+
                           |
          +----------------+----------------+
          |                                 |
+---------v---------+             +----------v----------+
|   Firestore DB    |             |   Firebase Storage  |
| Users, Teams,     |             | Images & Team Logos |
| Matches, Grounds, |             +---------------------+
| Leaderboards      |
+---------+---------+
          |
+---------v-------------------------------+
|         Google Maps API                 |
| Live Match Map & Nearby Player Discovery|
+---------+-------------------------------+
          |
+---------v-----------------------------+
|    QR Verification & Match Check-In   |
|    GPS Attendance & Anti-Fake System  |
+---------------------------------------+
```

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Next.js
* TypeScript
* Tailwind CSS
* Framer Motion
* Three.js / React Three Fiber

### Backend & Database

* Firebase Authentication
* Firebase Firestore
* Firebase Storage
* Firebase Cloud Messaging

### APIs & Services

* Google Maps API
* Geolocation API
* QR Code Generator & Scanner

---

## 📂 Main Modules

* Authentication
* User Profile
* Team Management
* Match Creation
* Opponent Finder
* Player Finder
* Live Cricket Map
* Ground Directory
* QR Match Verification
* Leaderboard
* Notifications
* Admin Dashboard

---

## 📱 Future Scope

* Mobile App (Android & iOS).
* Tournament management system.
* Live scoring integration.
* Match highlights and photo sharing.
* Cricket academy and club onboarding.
* Smart location alarms for nearby matches.
* Integration with wearable fitness devices.

---

## 🎯 Vision

**CrickMate aims to become the largest digital community for local and amateur cricket players by making it easier to connect, organize matches, discover grounds, and build trusted cricket networks.**

---

## 🤝 Contributing

Contributions, feature suggestions, and bug reports are always welcome. Feel free to fork the repository and submit pull requests to improve CrickMate.

---

## 📜 License

This project is developed for educational, research, and community-building purposes. Feel free to use and extend it under the MIT License.

---

### 🏏 **CrickMate — Find Players. Find Opponents. Play Cricket.**
