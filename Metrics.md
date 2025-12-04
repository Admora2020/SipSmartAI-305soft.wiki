Metrics
Purpose

This page describes the metrics SipSmart AI tracks to measure usage, performance, and user behavior. Metrics help evaluate how people use the app, monitor adoption and retention, and guide improvements for user experience and safety.

# HEART Framework Metrics

SipSmart follows the HEART framework for measuring product experience.
The categories are:

## Happiness

* Measures how satisfied users feel when using the app.

* Optional rating prompts after drink logging

* Feedback messages on ease of use

* Complaints or errors reported

## Engagement

* Measures how actively users participate in SipSmart’s core features.

* Number of drinks logged per session

* Frequency of using Golden Path

* Number of barcode scans

* Time spent in the app per session

* Weekly/monthly active users

## Adoption

* Measures how many new users start using SipSmart.

* Number of new accounts created (Firebase Auth)

* % of users who complete onboarding (profile setup)

* First drink logged after signup

## Retention

* Measures how many users return to the app over time.

* 7-day, 30-day, and 90-day returning users

* Days since last drink logged

* Returning at-risk users (those who rely on Golden Path)

## Task Success

* Measures how well users complete the main actions of the app.

* Successful barcode scans

* Failed barcode scans

* Successful drink saves

* Errors from API or Firestore

* Percentage of manual vs. scanned entries

## How Metrics Are Collected most are gathered automatically through:

* Firestore drink documents

* Barcode scan success/failure logs

* User authentication events

* Time-based activity (timestamps)

* Each drink entry stored in Firestore includes:

* ABV

* Volume

* Standard drinks

* Timestamp

* Risk level

* Scan type: "barcode" or "manual"

* BAC impact (for Golden Path calculations)

* These data points allow us to compute things like:

* drinks per day/week/month

* scan success rate

* average standard drinks

* sobriety timer accuracy

* retention patterns

## Privacy

Because SipSmart tracks drinking behavior, the app avoids storing unnecessary personal details.
Only:

* Anonymous Firebase User ID

* Drink entries

* Profile metrics (height, weight, tolerance)

* are stored, and users may delete their data at any time.

## Summary

SipSmart’s metrics help track:

* How often users log drinks

* How effective the barcode scanning is

* How many users return over time

* Whether users are engaging with Golden Path

* Overall drinking trends and safety indicators

These insights guide improvements to the app and help ensure a safe, helpful drinking-awareness experience.