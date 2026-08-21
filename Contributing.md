# Contributing

Contributions to Lucent Cycle are welcome.

The project is open source and contributions may include bug fixes, feature development, documentation improvements, accessibility enhancements, and design improvements.

## Before Contributing

Before making changes:

1. Review the existing documentation.
2. Check open issues and discussions for related work.
3. Avoid duplicating an existing issue or feature request.
4. Consider the project's privacy and usability principles when proposing changes.

## Development Workflow

A typical contribution follows this process:

**Fork → Branch → Develop → Test → Commit → Pull Request**

### 1. Fork the Repository

Create a fork of the Lucent Cycle repository on GitHub.

### 2. Create a Branch

Create a dedicated branch for your changes.

```bash
git checkout -b feature/your-feature
```

Use a descriptive branch name that reflects the purpose of the change.

### 3. Make Your Changes

Implement the change while maintaining the existing project structure and coding conventions.

For larger changes, consider opening an issue or discussion before beginning development.

### 4. Test

Test the application before submitting a pull request.

Check relevant functionality across supported screen sizes and verify that existing features continue to work.

For changes involving personal data, pay particular attention to privacy and local-storage behavior.

### 5. Commit

Use clear and descriptive commit messages.

Example:

```bash
git commit -m "feat: add CSV data export"
```

### 6. Push Your Branch

```bash
git push origin feature/your-feature
```

### 7. Open a Pull Request

Create a pull request against the main repository.

The pull request should explain:

* What was changed
* Why the change was made
* How it was tested
* Any limitations or known issues

## Areas for Contribution

Contributions may include:

### Features

* Data export and import
* Custom symptoms
* Improved predictions
* Notifications
* PWA functionality
* Additional themes

### Accessibility

* Improved keyboard navigation
* Better semantic markup
* Improved contrast
* Screen-reader support
* Accessible interaction patterns

### Design

* UI improvements
* Responsive layout improvements
* Theme development
* Usability improvements

### Documentation

* Technical documentation
* User guides
* Tutorials
* Bug documentation
* Translation and internationalization

### Testing

* Bug reproduction
* Cross-browser testing
* Responsive testing
* Feature testing

## Privacy Requirements

Privacy is a core principle of Lucent Cycle.

Contributions should avoid introducing unnecessary:

* Data collection
* Tracking
* Analytics
* Advertising
* Third-party requests
* Server-side storage of personal tracking information

Any feature that requires transmitting or remotely storing user data should clearly document how that data is handled and why the functionality is necessary.

## Code Quality

Contributors should aim to keep changes:

* Focused
* Readable
* Maintainable
* Well documented where necessary
* Consistent with the existing project structure

Avoid introducing unnecessary dependencies when the functionality can reasonably be implemented using the existing technology stack.

## Pull Requests

Pull requests should be focused on a specific improvement where possible.

Before submitting, ensure that:

* The application works as expected.
* Existing functionality has not been unnecessarily broken.
* Documentation has been updated where appropriate.
* No sensitive personal information has been included.
* The change follows the project's contribution guidelines.

## Full Contribution Guidelines

For the complete contribution process, coding conventions, and testing requirements, see [`[CONTRIBUTING.md](https://github.com/K-Viola28/Lucent-Cycle/blob/main/CONTRIBUTING.md)`](../blob/main/CONTRIBUTING.md).

