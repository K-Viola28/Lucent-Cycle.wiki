# Known Issues

This page documents known limitations, expected behaviour, and issues that may affect the current version of Lucent Cycle.

Issues may be updated or removed as they are resolved.

## Data Storage

### Local Storage Dependency

Lucent Cycle currently relies on browser `localStorage` for data persistence.

As a result, tracking data may be lost if the user clears the application's browser data or local storage.

**Status:** Known limitation

**Planned improvement:** Data export and import.

---

## Cross-Device Access

### No Built-In Synchronization

Data is currently stored locally and is not automatically synchronized between devices.

For example, information entered on one device will not automatically appear on another device.

**Status:** Known limitation

**Planned improvement:** Optional encrypted cross-device synchronization.

---

## Prediction Accuracy

### Estimates May Differ From Actual Cycle Events

Cycle predictions are based on available tracking information and configured cycle settings.

Natural variation, incomplete data, or changes in cycle patterns can result in predictions that differ from actual events.

**Status:** Expected behaviour

**Planned improvement:** Improved prediction model and greater use of historical cycle data.

---

## Browser Notifications

### Notification Availability

Local reminders depend on browser and device support and require the appropriate notification permission.

Notification behaviour may therefore differ between browsers and operating systems.

**Status:** Known limitation

**Planned improvement:** Expanded notification functionality.

---

## Data Portability

### No Current Export/Import

The current application does not yet provide the planned JSON/CSV export and import functionality.

**Status:** Planned feature

**Planned improvement:** Data export/import support.

---

## Custom Symptoms

### Limited Symptom Options

The current symptom tracker provides predefined symptom options. Users cannot yet create fully customized symptom categories.

**Status:** Planned improvement

**Planned improvement:** Custom symptom support.

---

## Internationalization

### English Interface

The current interface is primarily designed around English-language content.

**Status:** Planned feature

**Planned improvement:** Internationalization and additional language support.

---

## Reporting an Issue

If you encounter a bug or unexpected behaviour:

1. Check whether the issue is already documented here.
2. Confirm that you are using the latest version.
3. Reproduce the issue where possible.
4. Provide relevant details when opening an issue.
5. Avoid including sensitive personal tracking information in issue reports.

Issues can be reported through the repository's GitHub **Issues** section.

## Contributing Fixes

Developers who identify and resolve an issue are encouraged to submit a pull request following the project's contribution guidelines.

See [`[CONTRIBUTING.md](https://github.com/K-Viola28/Lucent-Cycle/blob/main/CONTRIBUTING.md)`](../blob/main/CONTRIBUTING.md) for the contribution process.

