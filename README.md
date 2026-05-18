# RAKTHA-VAHINI-PROJECT
THIS IS A SMART BLOOD DONOR APP
📌 Introduction

RaktaVahini is an Android-based Blood Management System developed using Kotlin and Jetpack Compose. The application is designed to help users register as blood donors and search for nearby blood donors during emergency situations. The system uses Firebase Realtime Database for storing donor information and location-based services for finding nearby donors.

🎯 Objective

The main objective of this project is to:

Provide quick access to blood donors
Simplify donor registration and searching
Help users during medical emergencies
Create a user-friendly mobile application for blood management
❗ Problem Statement

During emergency situations, finding blood donors quickly becomes difficult. Traditional methods consume time and lack proper communication. RaktaVahini solves this problem by providing a mobile application that connects donors and receivers efficiently using location and blood group filtering.

🛠 Technologies Used
Technology	Description
Kotlin	Main programming language
Android Studio	Development environment
Jetpack Compose	Modern UI toolkit
Firebase Realtime Database	Cloud database for donor storage
Google Location Services	Used for nearby donor detection
Material 3	UI design components
✨ Features
Donor Registration
Blood Group Selection
Nearby Donor Search
Distance-Based Filtering
Direct Calling Feature
Firebase Database Integration
Modern UI Design
Emergency Blood Search Support
⚙ Working of the Application
Step 1 – Donor Registration

Users enter:

Name
Blood Group
Location
Last Donation Date
Phone Number

The data is stored in Firebase Realtime Database.

Step 2 – Blood Search

Users:

Select required blood group
Choose search radius (10km / 20km)
Search nearby donors

The app filters donors based on:

Blood group
Distance
Donation eligibility
Step 3 – Contact Donor

The user can directly contact the donor using the call button available in the application.

📂 Project Structure
app/
 ├── manifests/
 ├── kotlin+java/
 │    └── com.example.raktavahini
 │         ├── MainActivity.kt
 │         └── ui.theme
 ├── res/
 └── Gradle Scripts/
📱 Advantages
Fast donor searching
Easy-to-use interface
Real-time data storage
Portable mobile application
Useful during emergencies
⚠ Limitations
Requires internet connection
Emulator cannot perform real phone calls
Location accuracy depends on GPS
🚀 Future Enhancements
OTP Login Authentication
Hospital Integration
Notification Alerts
AI-Based Emergency Prediction
Blood Availability Analytics
▶ How to Run the Project
Open project in Android Studio
Sync Gradle files
Start emulator or connect Android phone
Click Run ▶ button
Register donors and search blood groups
