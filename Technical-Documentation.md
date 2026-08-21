# Technical Documentation

## Overview

Lucent Cycle is a lightweight client-side web application built using standard web technologies.

The application does not require a backend server for its core functionality. Application state and user preferences are handled within the browser.

## Technology Stack

### HTML5

HTML provides the structure and semantic elements used throughout the application.

It is responsible for:

* Page structure
* Forms and controls
* Calendar elements
* Navigation and content sections
* Accessibility-related markup

### CSS3

CSS controls the application's visual presentation and responsive behaviour.

The styling includes:

* Responsive layouts
* Light and dark themes
* Glass-morphism visual elements
* Animations and transitions
* Component styling
* Mobile and desktop layouts

### Vanilla JavaScript

JavaScript provides the application's core functionality without relying on a frontend framework or external JavaScript dependencies.

It is responsible for:

* Application state
* Cycle calculations
* Predictions
* Symptom logging
* Calendar rendering
* User interactions
* Settings
* Local data persistence
* Theme management

## Application Data

Lucent Cycle uses the browser's `localStorage` API for client-side persistence.

The application stores information required to restore the user's state between browser sessions.

Conceptually, the data flow is:

**User Input → JavaScript State → localStorage → Application State → UI**

When relevant information is changed, the application updates its local state and persists the necessary information to browser storage.

## Cycle Calculations

The application uses recorded cycle information and user-configured settings to generate estimates for relevant cycle events.

These calculations include:

* Expected next period
* Estimated ovulation
* Estimated fertile window
* Cycle phase

The results are estimates based on available data and configured cycle parameters.

## Symptom Data

Symptom entries are associated with specific dates and stored locally.

The application can use these records to generate basic summaries and identify frequently logged symptoms.

## Theme Management

The application supports light and dark themes.

The selected theme is maintained as part of the user's locally stored preferences, allowing the interface to retain the selected appearance between sessions.

## Notification Handling

The application includes support for local browser reminders.

Notification behaviour depends on:

* Browser support
* User permission
* Device settings
* The application's reminder configuration

No server-side notification service is required for the local reminder functionality.

## Project Structure

The core application consists of three primary source files:

```text
Lucent-Cycle/
├── index.html
├── styles.css
└── script.js
```

Additional repository files provide documentation, licensing, contribution guidelines, version history, and project configuration.

## Development Principles

Development of Lucent Cycle follows several principles:

### Privacy First

Personal tracking information should remain under the user's control wherever practical.

### Lightweight Architecture

The application uses standard browser technologies without unnecessary dependencies.

### Responsive Design

The interface should remain usable across different screen sizes and devices.

### Accessibility

The interface should use appropriate semantic markup and clear interaction patterns.

### Maintainability

Application logic, styling, and structure are separated into their respective files to keep the project understandable and maintainable.

## Limitations

The current client-side architecture means that data is tied to the browser environment where it was created.

This creates limitations around:

* Cross-device synchronization
* Data recovery
* Browser-to-browser transfer
* Secure remote backup

Planned export/import and encrypted synchronization features may address some of these limitations in future versions.

## Future Technical Development

Potential technical improvements include:

* Data export and import
* Improved prediction algorithms
* Progressive Web App functionality
* Offline support
* Internationalization
* Additional accessibility improvements
* Optional end-to-end encrypted synchronization

