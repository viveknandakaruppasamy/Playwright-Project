# Playwright Automation Framework – SauceDemo

A UI test automation project built using **JavaScript, Playwright Test, and Page Object Model (POM)** to automate key e-commerce workflows on the SauceDemo application.

The project includes reusable page objects, custom fixtures, test data management, cross-browser testing, and Jenkins integration for automated test execution and HTML reporting.

## Project Overview

The framework automates important user journeys on [SauceDemo](https://www.saucedemo.com/), including login, product selection, cart operations, checkout, and order confirmation.

### Tech Stack

- **Language:** JavaScript
- **Automation Framework:** Playwright Test
- **Design Pattern:** Page Object Model (POM)
- **Test Management:** Custom Playwright Fixtures
- **Test Data:** JavaScript
- **Browsers:** Chromium, Firefox, WebKit
- **Reporting:** Playwright HTML Reporter
- **CI Tool:** Jenkins
- **Source Code Management:** Git and GitHub

## Project Structure

```text
Playwright-Project/
│
├── .github/
│
├── Pages/
│   ├── LoginPage.js
│   ├── InventoryPage.js
│   ├── CartPage.js
│   ├── CheckoutPage.js
│   ├── OverviewPage.js
│   └── FinalPage.js
│
├── Test Data/
│   └── loginData.js
│
├── fixtures/
│   └── baseTest.js
│
├── tests/
│   ├── login.spec.js
│   ├── login-negative.spec.js
│   ├── inventory.spec.js
│   ├── cart.spec.js
│   ├── empty-cart.spec.js
│   ├── checkout.spec.js
│   ├── overview.spec.js
│   └── final.spec.js
│
├── utils/
│   └── checkoutFlow.js
│
├── package.json
├── package-lock.json
└── playwright.config.js
```

## Key Features

### 1. Page Object Model (POM)

Implemented the Page Object Model to separate page interactions from test scripts.

Each application page has its own class containing:
- Locators
- Reusable interaction methods
- Page-specific validation methods

This improves code organization, maintainability, and reusability.

### 2. Custom Playwright Fixtures

Created custom fixtures using `base.extend()` to initialize and provide page objects to test cases.

This avoids repeatedly creating page objects inside individual tests.

### 3. Test Data Management

Maintained login test data separately in `Test Data/loginData.js`, including valid and invalid login credentials.

### 4. Reusable Checkout Workflow

Created a reusable checkout workflow utility to organize common e-commerce operations across page objects.

### 5. Cross-Browser Testing

Configured Playwright projects for:

- Chromium
- Firefox
- WebKit

### 6. HTML Reporting

Configured Playwright's built-in HTML reporter to generate detailed test execution reports.

### 7. Jenkins Integration

Integrated the automation framework with Jenkins using a Freestyle Project.

The Jenkins job:
1. Clones the GitHub repository.
2. Checks out the `main` branch.
3. Cleans the workspace before execution.
4. Installs dependencies using `npm ci`.
5. Installs Playwright browsers.
6. Executes the automated test suite.
7. Archives the HTML test report.

## Automated Test Scenarios

| Test File | Coverage |
|---|---|
| login.spec.js | Valid user login |
| login-negative.spec.js | Invalid login and error validation |
| inventory.spec.js | Add products and verify cart count |
| cart.spec.js | Cart product validation and navigation |
| empty-cart.spec.js | Empty cart validation |
| checkout.spec.js | Checkout information submission |
| overview.spec.js | Order summary, payment, shipping and price validation |
| final.spec.js | Order confirmation and return to inventory |

## Jenkins Execution Results

The project was executed successfully through Jenkins.

**Latest recorded execution:**

- Total tests passed: 24
- Failed tests: 0
- Execution time: Approximately 1.2 minutes
- Workers: 1
- Browser projects: Chromium, Firefox, and WebKit
- Build status: SUCCESS

Jenkins also archived the generated HTML test report.

## Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Visual Studio Code or another code editor

### 1. Clone the Repository

```bash
git clone https://github.com/viveknandakaruppasamy/Playwright-Project.git
```

### 2. Navigate to the Project

```bash
cd Playwright-Project
```

### 3. Install Dependencies

```bash
npm ci
```

### 4. Install Playwright Browsers

```bash
npx playwright install
```

## Running Tests

### Execute All Tests

```bash
npx playwright test
```

### Run Tests in Chromium

```bash
npx playwright test --project=chromium
```

### Run Tests in Firefox

```bash
npx playwright test --project=firefox
```

### Run Tests in WebKit

```bash
npx playwright test --project=webkit
```

### Generate HTML Report

```bash
npx playwright show-report
```

## Jenkins Build Commands

The Jenkins Windows batch build step uses:

```bat
@echo off
cd /d %WORKSPACE%

call npm ci
call npx playwright install --with-deps

set CI=true
call npx playwright test --reporter=html
```

The Jenkins HTML Publisher configuration archives the generated report for viewing after the build.

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing a maintainable Playwright automation framework.
- Implementing the Page Object Model.
- Creating and using custom fixtures.
- Managing test data separately.
- Writing UI automation tests and assertions.
- Performing cross-browser test execution.
- Integrating automated tests with Jenkins.
- Generating and publishing HTML test reports.

## GitHub Repository

[Playwright Automation Project – GitHub](https://github.com/viveknandakaruppasamy/Playwright-Project)

---

**Project:** SauceDemo UI Test Automation  
**Framework:** Playwright Test  
**CI Integration:** Jenkins
