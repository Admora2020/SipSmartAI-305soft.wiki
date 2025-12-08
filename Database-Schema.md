## Database Schema

## Purpose

Detail the structure of the Firestore database used in the app.

## Database Diagram

<img width="708" height="1060" alt="image" src="https://github.com/user-attachments/assets/0c64c44a-645a-45c4-a330-3d454bdf0625" />

## Collections and Documents

Users Collection

Each user has a document identified by their Firebase Authentication UID.

Fields include:

* email: string
* display_name: string
* created_time: timestamp
* photo_url: string
* uid: string

## Drinks Subcollection (users/{userId}/drinks)

Fields include:

* abv: number
* currentTime: timestamp
* currentTimeMs: number
* drinkKey: string
* name: string
* removed: boolean
* size_ml: number
* totalsDocId: string

## drinkTotals Collection

Fields include:

* count: number
* createdAt: timestamp
* docId: string
* drinkKey: string
* lastAddedAt: timestamp
* name: string
* ownerUid: string
* removed: boolean
* size_ml: number
* updatedAt: timestamp

## drinkPresets Collection

Fields include:

* drink_abv: number
* drink_name: string
* drink_size: number
* drink_size_type: string (ex: “ml”)
* user: reference to the user document

## dailyLogs Collection

Fields include:

created_time: timestamp
date: timestamp
total_drinks: number
total_ml_consumed: number
userRef: reference to the user document

## surveyresponse Collection

Fields include:

rating: number (1–5)
rating_des: string description of the rating

## Data Relationships
Each main user document contains several subcollections attached to their UID.
A user can have many drink entries stored under users drinks.
drinkTotals documents are linked to a user via the owner field.

## Summary

The SipSmart Firestore schema is built to support fast, real-time data operations for drink logging and BAC tracking. It keeps user-specific data isolated while enabling detailed analytics like total drink counts, daily consumption summaries, and customizable drink presets. The structure is also flexible for future expansion, such as adding health insights, streak tracking, or recommendation features.


