## Backend Services 

Purpose

This page explains how SipSmart uses backend services to support account management, drink tracking, BAC calculations, and overall user data flow. The app uses Firebase for authentication and secure storage, while FlutterFlow handles all custom logic through local custom functions.

## Authentication

Purpose

Firebase Authentication manages all sign-in and sign-up activity for SipSmart. It ensures user accounts are secure and provides each user with a unique ID that ties their drink data and profile information together.

How It’s Used

* Users sign up or sign in using email + password.
* Once authenticated, Firebase issues the user a secure session token.
* The user is redirected to the Golden Path dashboard.
* All data stored in Firestore references the user’s authentication UID.

Authentication Method

Email & Password Authentication
SipSmart uses Firebase’s built-in email/password auth because it’s simple, secure, and fits the needs of the project.

## Firestore Database

Purpose

Firestore stores all persistent user data, including:

* User profile (weight, height, tolerance level, sex)
* Drink entries
* Calculated results (BAC, progress, timestamps)
* User preferences
* The database automatically links data to authenticated users using their uid.

How It’s Used in the App

When a user adds a drink, a document is created under their /user/ drinks collection.
* The Golden Path dashboard reads these documents to calculate:
* total grams of alcohol
* BAC
* standard drinks
* risk levels
* Editing or deleting a drink updates the user's Firestore data in real time.

## Custom Functions (FlutterFlow)

Purpose

Because SipSmart doesn’t use Cloud Functions, all core calculations are performed locally using FlutterFlow Custom Functions.

These functions power SipSmart’s logic and user feedback.

Examples of functions you use:
* calculateBac()
* Calculates a live BAC estimate using:
* total alcohol consumed (grams)
* user weight
* biological sex
* time since first drink

## Backend Summary

SipSmart’s backend is designed to be lightweight, fast, and easy to maintain. Instead of using server-side code or Cloud Functions, the app relies on Firebase and a set of custom FlutterFlow functions to handle everything the user does.

Here’s what the backend actually does:

  Firebase Authentication
* Handles all account creation, login, and identity management. Every user interaction is tied to their secure Firebase UID.

  Firebase Database
* Stores user profile data, drink logs, and progress information. Updates happen in real time so the Golden Path dashboard always shows fresh data.

 Custom Functions (FlutterFlow)
* These functions handle all calculations—BAC, progress ratios, time until sober, drink formatting, age checks, and more. Everything runs instantly on the device.