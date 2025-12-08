Welcome to the SipSmartAI-305soft wiki!

# Welcome to the SipSmart AI Wiki!
Table of Contents

* [API Documentation](https://github.com/Admora2020/SipSmartAI-305soft/wiki/API-Documentation)
* [Architecture](https://github.com/Admora2020/SipSmartAI-305soft/wiki/Architecture)
* [Backend Services](https://github.com/Admora2020/SipSmartAI-305soft/wiki/Backend-Services)
* [Database Schema](https://github.com/Admora2020/SipSmartAI-305soft/wiki/Database-Schema)
* [Metrics](https://github.com/Admora2020/SipSmartAI-305soft/wiki/Metrics)
* [Overview](https://github.com/Admora2020/SipSmartAI-305soft/wiki/Overview)
* [UX Flow](https://github.com/Admora2020/SipSmartAI-305soft/wiki/UX-Flow)

# What is SipSmart AI?

Project Name: SipSmart AI

Goal:

SipSmart AI is designed to help people understand their drinking habits in a simple and accurate way. The app gives users real-time information like estimated BAC, sober-time countdowns, and standard drink measurements so they know exactly where they stand throughout the night. By scanning barcodes or choosing from preset drinks, users can log a drink in seconds and instantly see the impact.

Objectives:

The main goal of SipSmart AI is to make drinking safer and more mindful. Instead of guessing how a drink affects you, the app shows clear numbers and visuals based on your personal info (weight, height, tolerance, etc.). This helps users make better decisions, avoid risky situations, and stay aware while still enjoying their night.

Description:

SipSmart AI is a lightweight, easy-to-use app that tracks your drinks and calculates your estimated BAC using your personal profile and the alcohol content of the drinks you log. The Golden Path dashboard updates instantly every time you add a drink, showing your BAC level, how long until you’re sober, and your overall risk level. Users can update their profile at any time, scan drinks with the camera, or pick from preset drink options to keep everything fast and accurate.

# Main Features

* Personalized BAC Tracking
 BAC updates automatically based on your height, weight, tolerance, and drinks logged.

* Sober-Time Countdown
 See exactly how long until your BAC drops back to 0.00.

* Barcode Scanner
 Scan any drink and automatically pull up its ABV and details.

* Drink Presets + Manual Entry
 Choose common drinks or enter your own custom drink.

* Golden Path Dashboard
 A clean, real-time overview of BAC, risk level, and drinking progress.

* Drink History
 View past drinks, dates, and stats to understand your habits over time.

* Profile Settings
 Update your info anytime to keep calculations as accurate as possible.

# Technologies

* FlutterFlow — Frontend app development

* Firebase Authentication — User sign-in and account security

* Firestore Database — Stores drinks, profile info, and history

* Dart — Custom functions (BAC calculation, sober time, conversions)