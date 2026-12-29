# Playwright BDD Automation Framework

## Introduction

A well-organized automation framework makes test development and maintenance easier.

For this project, I worked with JavaScript, Playwright, and BDD. The framework follows a modular structure, with separate areas for test scenarios, automation logic, test data, configuration, and reporting.

Here is a look at how the framework is organized.

## 1. Project Dependencies – package.json

The `package.json` file defines the project dependencies and scripts.

Some of the main libraries used are:

| Dependency | Purpose |
|---|---|
| `@playwright/test` | Browser automation |
| `playwright-bdd` | BDD integration |
| `allure-playwright` / `allure-commandline` | Test reporting |
| `dotenv` | Environment configuration |
| `winston` | Execution logging |
| `xlsx` | Excel data reading |
| `@types/node` | Node.js type definitions |

Together, these libraries support browser automation, BDD execution, logging, test data management, and reporting.

## 2. Environment Configuration – .env

The `.env` file stores environment-specific values, such as the application URL and Excel test-data path.

These values can be updated without modifying the automation code.

## 3. Test Execution Configuration – playwright.config.js

This file controls how the tests are executed.

The important configurations include:

- **Parallel execution:** Allows multiple tests to run simultaneously.
- **Workers:** Three workers are configured in the CI environment.
- **Retries:** Failed tests can be retried up to two times.
- **Browsers:** Chromium, Firefox, and WebKit are configured for cross-browser testing.
- **Screenshots:** Captured automatically when a test fails.
- **Traces:** Collected when a test is retried for the first time.
- **Reports:** Line, Allure, and HTML reporting are configured.

## 4. BDD Implementation – Features and Steps

BDD is implemented through two main folders.

### Features

Feature files describe application behavior using Given, When, and Then.

For example, a Program module scenario can describe creating a program, searching for it, and verifying the result.

The scenarios focus on expected application behavior rather than the underlying automation code.

### Steps

Step definition files connect the feature steps to the automation methods.

When Playwright-BDD executes a step, it finds the matching definition, which uses the appropriate page object and calls its method.

## 5. Page Object Model – Pages

The `pages` folder follows the Page Object Model (POM).

Each module has its own page class containing locators and methods for actions such as creating, searching, editing, and deleting records.

For example, `ProgramPage` handles interactions related to the Program module.

This keeps page interactions separate from scenario definitions.

## 6. Custom Fixtures – Fixtures

Fixtures manage the creation and availability of page objects.

For example, the `programPage` fixture provides the `ProgramPage` object to the step definitions whenever it is needed.

Instead of repeatedly creating page objects, the fixture handles this setup.

## 7. Scenario Hooks – Hooks

Hooks execute common actions before or after scenarios.

An after-scenario hook is used to write execution logs. This allows logging to happen automatically after each scenario without adding the same logging code to every step definition.

## 8. Reusable Utilities – Utils

The `utils` folder contains three helper files:

- `ExcelReader.js` – Reads test data from Excel.
- `logger.js` – Records execution details.
- `cleanAllure.js` – Clears previous Allure results before a new test run.

## 9. Test Data Management – testData

The `testData` folder contains `testData.xlsx`, which stores data for different application modules.

`ExcelReader` retrieves the required data and makes it available to the automation code.

This separates test data from test implementation.

## 10. CI Integration – GitHub Actions and Jenkins

The framework supports automated execution through two CI tools.

- **GitHub Actions:** The `.github/workflows/playwright.yml` file defines the workflow for running tests.
- **Jenkins:** The `Jenkinsfile` defines the test execution through Jenkins.

These integrations allow automation tests to run through CI pipelines instead of relying only on local execution.

## 11. BDD Design Decisions – Background and Rule

During framework development, I considered different ways to handle login.

Initially, I thought about using logged-in storage to avoid repeating the login process.

However, I decided to use `Background` because it was a simpler approach for this project. The login steps run before each scenario.

Another useful BDD feature I used was `Rule`.

When different groups of scenarios required different common setup steps, I organized them under separate Rules. Each Rule can have its own Background.

This allowed me to maintain different setup steps within the same feature file.

## Conclusion

The framework brings together several components, each with a specific responsibility:

- Feature files define the scenarios.
- Step definitions connect scenarios to automation.
- Page classes handle application interactions.
- Fixtures manage page objects.
- Hooks handle common scenario tasks.
- Utilities support logging, Excel reading, and report cleanup.
- Configuration files control execution.
- CI tools support automated test runs.

The main takeaway from this project is that a good automation framework is not just about writing test scripts. The way the code is structured and how its components work together are equally important.
