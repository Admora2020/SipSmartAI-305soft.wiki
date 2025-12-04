## Architecture

The SipSmart app follows a clean client-to-cloud architecture that connects the FlutterFlow frontend, a cloud API service for barcode lookups, and Firebase for authentication and data storage. This section describes how each major component interacts and how data flows through the system.

# System Architecture Diagram

<img width="686" height="696" alt="ach" src="https://github.com/user-attachments/assets/6044fbaf-f22b-4e85-a17c-9e5cfdf9696e" />

## Architecture Overview

SipSmart is built using a three-layer architecture:

1. Frontend (FlutterFlow / Flutter)

The frontend handles all user interactions and UI logic. It includes:

1. Sign In / Sign Up
2. Golden Path dashboard (main user screen after login)
3. Add Drink screen
4. Barcode Scanner screen
5. Drink History
6. Profile / Settings

The frontend triggers API calls and sends structured drink data to the backend.

# API / Cloud Function Layer

SipSmart uses an external API to look up drink information by barcode.

External Barcode API
Returns drink product data (name, brand, size, images, etc.)

Cloud Logic (in-app)
After API data returns, SipSmart calculates:
  Standard drinks
  Risk level
  Time-to-sober estimations (shown in Golden Path)

This layer connects the barcode scanner to meaningful drink insights.

Backend (Firebase Services)
Firebase Authentication

Used for:

account creation
login
secure access to personal drink data
Once the user signs in, they are sent directly into the Golden Path main screen.
Firestore Database

Stores:

User drink entries
Calculated data (standard drinks, ABV, timestamps, risk levels)
Profile info (height, weight, tolerance, gender, etc.)

# Components

Frontend

FlutterFlow widgets and custom components
Local and global state (current drink, risk level, etc.)
App navigation and UI state transitions
API Layer
REST API call to retrieve drink metadata
Lightweight internal “cloud logic” to compute drink metrics

Backend

Firebase Auth
Firebase Firestore

# Summary

SipSmart’s architecture keeps things simple and scalable: Frontend handles UI, scanning, and calculations. API layer fetches drink details using external barcode lookup. Backend securely authenticates users and stores all drink data. Golden Path dynamically updates based on Firestore changes. This structure makes the app fast, modular, and easy to maintain.