# JenkinsQA — Cypress E2E Test Suite

End-to-end UI test suite for the [Jenkins](https://www.jenkins.io/) web application, built with **Cypress 12** and **JavaScript** as part of the RedRover School QA Automation course.

## Stack

| Tool | Purpose |
|------|---------|
| [Cypress 12](https://www.cypress.io/) | E2E test framework |
| [cypress-real-events](https://github.com/dmtrKovalenko/cypress-real-events) | Native browser event simulation (hover, drag) |
| JavaScript (ES6+) | Test language |
| JUnit Reporter | XML reports for CI integration |
| GitHub Actions | CI pipeline (`.github/workflows`) |

## Project structure

```
cypress/
├── e2e/          # 170+ spec files grouped by feature
├── fixtures/     # Test data (JSON)
└── support/      # Custom commands and global hooks
```

## Coverage highlights

Tests cover core Jenkins UI flows across multiple feature areas:

- **Navigation** — breadcrumbs, dropdown menus, dashboard links
- **Job management** — create/configure Freestyle, Pipeline, Multibranch Pipeline, Folder
- **Build history** — sorting, filtering, deleting builds
- **User flows** — admin dropdown, My Views, notifications, search
- **Descriptions** — add/edit descriptions across different entity types

## Key techniques used

- `beforeEach` / `afterEach` hooks for state setup and cleanup
- Fixtures for test data separation
- `cy.intercept()` for network request handling
- `cypress-real-events` for hover and native browser interactions
- Parameterised tests via `forEach` over fixture arrays
- Environment variables via `cypress.env.json` (not committed)
- JUnit XML reports for CI integration

## Getting started

**Prerequisites:** Node.js 16+, a running Jenkins instance (local or Docker)

```bash
# Install dependencies
npm ci

# Copy and configure environment file
cp cypress.env.json.example cypress.env.json
# Edit cypress.env.json with your Jenkins credentials and port

# Open Cypress Test Runner
npx cypress open

# Run all tests headlessly
npx cypress run
```

### Jenkins via Docker (quickest setup)

```bash
docker run -p 8080:8080 jenkins/jenkins:lts
```

Then set `local.port` to `8080` in `cypress.env.json`.

## Environment configuration

```json
{
  "local.admin.username": "your-username",
  "local.admin.password": "your-password-hash",
  "local.port": 8080
}
```

## Author

[Inna Shkhagosheva](https://github.com/InnaGGB) — QA Engineer  
Course: RedRover School · QA Automation (JavaScript + Cypress)
