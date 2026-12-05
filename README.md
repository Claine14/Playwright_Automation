# Sauce Demo UI Automation Testing with Playwright & Cucumber

## Project Overview

This project contains automated UI test scripts developed using **Playwright** and **Cucumber (BDD)** for the Sauce Demo Shopify storefront. The automation focuses on validating core e-commerce functionalities such as homepage navigation, product catalog, product detail, search, shopping cart, and customer account pages through positive and negative test scenarios.

## Objectives

- Validate critical business functionalities of the storefront.
- Reduce manual regression testing effort.
- Ensure application stability after system changes.
- Demonstrate QA Automation skills using Playwright, TypeScript, and BDD (Gherkin).

## Application Under Test

- **Application:** Sauce Demo (Shopify demo storefront)
- **URL:** https://sauce-demo.myshopify.com
- **Automation Tool:** Playwright
- **BDD Framework:** Cucumber (Gherkin)
- **Language:** TypeScript
- **Design Pattern:** Page Object Model (with a shared `PageManager`)

## Test Coverage

### Test Scenario: Homepage & Global Navigation (`@home`, `@smoke`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Verify homepage branding, initial cart state, and featured products | Positive Testing | Automated | Independent |
| Navigate to Catalog, Blog, About Us via main menu | Positive Testing (Data-Driven) | Automated | Independent |
| Navigate to Log In and Sign up via top header | Positive Testing (Data-Driven) | Automated | Independent |
| Navigate to product detail from featured product | Positive Testing | Automated | Independent |

### Test Scenario: Catalog (`@catalog`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Verify all catalog products, prices, and sold-out badges | Positive Testing | Automated | Independent |
| Open an in-stock product from the catalog | Positive Testing | Automated | Independent |

### Test Scenario: Product Detail (`@pdp`, `@smoke`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| View in-stock product details and add item to cart | Positive Testing | Automated | Independent |
| Verify sold-out product cannot be added to cart | Negative Testing | Automated | Independent |

### Test Scenario: Search (`@search`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Verify initial search page state | Positive Testing | Automated | Independent |
| Search for an existing product keyword | Positive Testing | Automated | Independent |
| Search for a non-existent keyword | Negative Testing | Automated | Independent |

### Test Scenario: Shopping Cart (`@cart`, `@smoke`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Verify empty cart state and Continue Shopping navigation | Positive Testing | Automated | Independent |
| Add item, update quantity, remove item, and verify cart totals | Positive Testing (End-to-End) | Automated | Independent |
| Proceed to checkout from a populated cart | Workflow Testing | Automated | Independent |

### Test Scenario: Account (`@account`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Reject login attempt with invalid credentials | Negative Testing | Automated | Independent |
| Navigate from Login to Create Account and verify form fields | Validation Testing | Automated | Independent |

### Test Scenario: Blog & Info (`@info`)

| Test Case | Test Design Technique | Status | Execution Strategy |
|-----------|----------------------|--------|--------------------|
| Verify Blog page displays published store news | Positive Testing | Automated | Independent |
| Verify About Us page and footer navigation | Positive Testing | Automated | Independent |

## Project Structure

```
Playwright_Automation/
├── .github/
│   └── workflows/
│       └── playwright.yml          # GitHub Actions CI workflow
├── env/
│   └── .env.example                # Environment configuration template
├── src/
│   ├── config/                     # Environment loader
│   ├── features/                   # Gherkin feature files
│   ├── page-objects/               # Page Object Model
│   │   └── base/                   # BasePage, ListingBasePage, PageManager
│   ├── step-definitions/           # TypeScript step definitions
│   │   ├── hooks/                  # Cucumber hooks & browser context fixture
│   │   └── world/                  # Custom Cucumber World
│   └── utils/                      # Timeout & price helpers
├── cucumber.js                     # Cucumber configuration
├── playwright.config.ts            # Playwright configuration
├── tsconfig.json
├── package.json
└── README.md
```

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Playwright | Browser Automation Engine |
| Cucumber (Gherkin) | BDD Test Specification |
| TypeScript | Scripting Language |
| ts-node | TypeScript Runtime for Cucumber |
| dotenv | Environment Configuration |
| Prettier | Code Formatting |
| GitHub Actions | CI/CD Pipeline |
| Git & GitHub | Version Control & Source Code Repository |

## How to Run

### Prerequisites

- Node.js 20 or later
- npm

### Steps

1. Clone repository

   ```bash
   git clone https://github.com/Claine14/Playwright_Automation.git
   cd Playwright_Automation
   ```

2. Install dependencies and Playwright browser

   ```bash
   npm install
   npx playwright install chromium
   ```

3. Set up environment configuration

   ```bash
   cp env/.env.example env/.env
   ```

4. Run the tests

   ```bash
   # Run all UI scenarios
   npm run test:ui

   # Run smoke tests only
   npm run test:ui:smoke

   # Run cart tests only
   npm run test:ui:cart

   # Run in parallel (2 workers)
   npm run test:ui:parallel
   ```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BASE_URL` | `https://sauce-demo.myshopify.com` | Application under test |
| `BROWSER` | `chromium` | Browser used for execution |
| `HEADLESS` | `true` | Set to `false` to watch the browser run |
| `CUCUMBER_TIMEOUT` | `30000` | Cucumber step timeout (ms) |
| `PLAYWRIGHT_TIMEOUT` | `30000` | Playwright test timeout (ms) |
| `ACTION_TIMEOUT` | `15000` | Playwright action timeout (ms) |
| `NAVIGATION_TIMEOUT` | `20000` | Playwright navigation timeout (ms) |

## Test Reports

After each run, reports are generated in the `reports/` folder:

- `reports/cucumber-report.html` — HTML report
- `reports/cucumber-report.json` — JSON report

## CI/CD

Tests run automatically through **GitHub Actions** on every push and pull request to `main` / `master`. The workflow:

1. Checks out the repository and sets up Node.js 20
2. Installs dependencies (`npm ci`) and Playwright Chromium
3. Runs the Cucumber UI tests in headless mode
4. Uploads the Cucumber report as a build artifact (`cucumber-ui-report`)


## Author

**Claine**

QA Automation Engineer Portfolio Project
