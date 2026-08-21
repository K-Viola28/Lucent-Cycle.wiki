# Data & Privacy

Privacy is a core design principle of Lucent Cycle.

The application is designed to allow users to track cycle and symptom information without creating an account or sending personal tracking data to a remote server.

## Data Storage

Lucent Cycle stores application data using the browser's **`localStorage`**.

This means that data is stored within the browser on the user's device rather than in a centralized application database.

Stored information may include:

* Period start dates
* Symptom logs
* Cycle length settings
* Period length settings
* Theme preference
* Reminder preference

## No User Accounts

Lucent Cycle does not require users to create an account or provide personal identification information to use its core functionality.

There is no login system associated with the application's current architecture.

## No Server-Side Tracking Data

The application is designed without a backend service for storing users' cycle or symptom information.

Tracking data entered into Lucent Cycle remains within the browser's local storage.

## No Analytics or Tracking

Lucent Cycle does not intentionally include:

* Analytics services
* Tracking pixels
* Advertising trackers
* User profiling
* Third-party tracking mechanisms

The application is designed to minimize external data exposure.

## Browser Storage Considerations

Local storage provides privacy benefits, but it also means that users are responsible for the security of the device and browser where their information is stored.

For example, stored data may be lost if the user:

* Clears the site's browser data
* Clears local storage
* Resets browser settings
* Uses a different browser or device

Users should consider maintaining a backup if they need to preserve their records.

## Browser Synchronization

If browser synchronization is enabled through the user's browser or account, locally stored information may potentially be synchronized according to that browser provider's policies.

Lucent Cycle does not control or manage such browser-level synchronization.

## Data Sharing

Lucent Cycle does not intentionally collect or sell users' cycle or symptom information.

The application does not provide a mechanism for sharing personal tracking data with third parties through a backend service.

## Future Data Features

Future versions may introduce functionality such as:

* Data export
* Data import
* Cross-device synchronization
* End-to-end encrypted synchronization

Any future feature involving remote storage or transmission of personal information should be evaluated carefully and documented before implementation.

## User Responsibility

Because Lucent Cycle stores information locally, users should protect access to the device and browser where their data is stored.

Users should also understand that local storage is not equivalent to encrypted storage.

## Security Considerations

Lucent Cycle's privacy model reduces the need for centralized storage, but local storage should not be treated as a secure vault for sensitive information.

Users should keep their operating system, browser, and device security controls up to date.

## Medical Disclaimer

Lucent Cycle is a personal tracking and wellness tool.

It does not provide medical diagnosis, treatment, or professional medical advice. Predictions and wellness suggestions should not be used as a substitute for consultation with a qualified healthcare professional.

---

For the complete privacy policy, see [`[PRIVACY.md](https://chatgpt.com/blob/main/PRIVACY.md)`](../blob/main/PRIVACY.md).

