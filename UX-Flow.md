## UX Flow

Purpose
The purpose of the UX Flow section in SipSmart’s developer documentation is to clearly describe how users move through the app and how each screen responds to user actions. This helps developers understand:

* The expected user journey

* The sequence of screens and interactions

* How data flows between UI components

* Edge cases and decision points

* How frontend actions trigger backend updates

By mapping out the full experience—from signing in, completing onboarding, logging drinks, scanning barcodes, and viewing sober-time progress—developers can maintain consistent, intuitive, and user-friendly interfaces.
This documentation also ensures proper alignment between UI/UX design and technical implementation.

## Wireframes

Below is an overview of the main wireframe screens used within SipSmart AI. These wireframes represent the layout structure, navigation flow, and key UI elements shown to users.

<img width="2000" height="1000" alt="image" src="https://github.com/user-attachments/assets/54d0c39b-47a3-4b41-ae7f-ad2d6d20dcdb" />

## Initial Screen

<img width="549" height="1188" alt="image" src="https://github.com/user-attachments/assets/da4b34e7-9e6a-4af7-90b3-e7ed4c5beec0" />

# Login Page

<img width="546" height="1179" alt="image" src="https://github.com/user-attachments/assets/33987f55-8a88-4fce-830b-081acef9dde0" />

# Create Account Page

<img width="544" height="1183" alt="image" src="https://github.com/user-attachments/assets/d2970951-f8e4-47e7-82b8-ba167d58b395" />

# Age / Gender Page

<img width="549" height="1193" alt="image" src="https://github.com/user-attachments/assets/fe46987f-0965-4541-93fe-cba0988d94ac" />

# Height Page

<img width="542" height="1179" alt="image" src="https://github.com/user-attachments/assets/c5b2e3cd-825f-40e6-8ee3-338645f87726" />

# Weight Page

<img width="549" height="1188" alt="image" src="https://github.com/user-attachments/assets/a0d9a3b4-dfe9-4dea-b899-989b0b198bbf" />

# Tolerance Level

<img width="551" height="1177" alt="image" src="https://github.com/user-attachments/assets/18e24c5d-91b4-4f91-9e5a-a40039d0025c" />

# Profile Editing

<img width="542" height="1165" alt="image" src="https://github.com/user-attachments/assets/8b3396d4-4d20-43fa-befb-e000ac509ce9" />

# NPS

<img width="540" height="1179" alt="image" src="https://github.com/user-attachments/assets/7402559f-0bab-462e-89a7-69626c7c0bd5" />

# The Golden Path

<img width="551" height="1181" alt="image" src="https://github.com/user-attachments/assets/0091e7d1-d020-440b-9456-029b98ac313b" />

##App Screen Flow

The app screen flow describes how users move through SipSmart from the moment they open the app to logging drinks and tracking their progress. The experience begins with the user either creating an account or logging into an existing one. First-time users are taken through an onboarding sequence where they provide key information such as their birthday, gender, height, weight, and alcohol tolerance. This data is used to personalize BAC calculations and sober-time estimates. After onboarding, users arrive at the Golden Path dashboard, which becomes the main hub of the app. From here, they can view their BAC, remaining sober time, standard drinks consumed, and their overall risk level. The Golden Path also allows users to quickly add drinks, access their profile, and update personal information.

When adding a drink, users can choose from preset drink options, manually input drink details, or use the barcode scanner to automatically retrieve product information. Once a drink is saved, the app writes the entry to Firestore, and the Golden Path updates instantly to reflect the user’s new BAC and sober-time calculations. Users can repeat this process, update their profile, or continue tracking their night through the Golden Path.

##Flowchart Description

The screen flow begins with the user signing up or logging into the app. If the user is new, they proceed through a guided onboarding flow that collects essential details needed for accurate BAC tracking. Once onboarding is complete, the user is directed to the Golden Path, which serves as the central dashboard for monitoring drinking progress. From the Golden Path, users can navigate to the Add Drink screen, where they choose between presets, manual entry, or barcode scanning. Depending on the option selected, the user either enters drink information or scans a barcode, and the app pre-fills details retrieved from an external API. After confirming the drink, the data is saved to Firestore and the user returns to the Golden Path, which now reflects updated drink totals, risk levels, and sober-time calculations.

<img width="3000" height="1039" alt="image" src="https://github.com/user-attachments/assets/6817cdd1-bd24-4d86-b954-32cf44a51621" />







