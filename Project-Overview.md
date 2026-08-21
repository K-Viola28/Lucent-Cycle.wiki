# Project Overview

## Introduction

Lucent Cycle is a browser-based cycle-tracking application designed around three principles: **clarity, comfort, and privacy**.

The application provides tools for recording menstrual cycle information, tracking symptoms, viewing cycle-related predictions, and identifying patterns over time.

Unlike services that require accounts or cloud-based storage, Lucent Cycle is designed to keep personal tracking data on the user's device through browser-based local storage.

## Problem

Cycle-tracking applications often require users to create accounts and provide personal information to external services.

For users who want to track their cycle without maintaining an online account or sharing personal tracking data, this can create unnecessary privacy concerns.

Lucent Cycle approaches the problem by providing core cycle-tracking functionality while keeping user data locally stored in the browser.

## Objectives

The primary objectives of Lucent Cycle are to:

1. Provide a simple interface for recording cycle information.
2. Allow users to track symptoms over time.
3. Present cycle information through an intuitive calendar.
4. Provide estimated cycle-related dates based on recorded information.
5. Help users identify basic patterns in their logged data.
6. Provide a responsive experience across desktop and mobile devices.
7. Keep personal tracking data stored locally on the user's device.
8. Avoid unnecessary accounts, tracking, advertising, and server-side data collection.

## Scope

Lucent Cycle currently focuses on personal cycle tracking and related wellness information.

### Included

* Period start-date tracking
* Cycle and period-length configuration
* Calendar visualization
* Symptom logging
* Cycle predictions
* Fertile-window and ovulation estimates
* Basic cycle and symptom insights
* Phase-specific wellness suggestions
* Light and dark themes
* Local browser storage
* Responsive design

### Outside the Current Scope

The application does not currently provide:

* Medical diagnosis
* Professional medical advice
* Clinical decision-making
* Cloud-based account synchronization
* Guaranteed prediction accuracy
* A replacement for professional healthcare services

## Privacy Model

Privacy is a core design consideration of Lucent Cycle.

User data is stored using the browser's `localStorage`. The application does not require an account and is designed without server-side storage or analytics.

The locally stored information includes:

* Period start dates
* Symptom logs
* Cycle-length settings
* Period-length settings
* Theme preferences
* Reminder preferences

Users remain responsible for protecting access to the device and browser where their data is stored.

## Design Philosophy

Lucent Cycle uses a minimal and calming visual style intended to make personal tracking feel approachable rather than clinical or overwhelming.

The interface incorporates:

* Soft visual elements
* Responsive layouts
* Light and dark themes
* Clear information hierarchy
* Simple interaction patterns
* Visual calendar indicators

## Technical Approach

Lucent Cycle uses a lightweight frontend architecture based on standard web technologies:

**HTML5 → CSS3 → Vanilla JavaScript → Browser Local Storage**

The application does not depend on a backend service for its core functionality.

## Project Direction

Future development will focus on improving functionality while maintaining the project's emphasis on privacy, usability, and accessibility.

Planned areas include data export and import, improved prediction functionality, additional customization, internationalization, progressive web application capabilities, and optional encrypted synchronization.
