# Copilot Instructions for mcpplaywright

## Project Overview
- This project is a Playwright-based end-to-end (E2E) test suite for web applications.
- Tests are written in TypeScript and organized under the `tests/` and `tests-examples/` directories.
- The main configuration is in `playwright.config.ts`.

## Key Workflows
- **Running Tests:**
  - Use Playwright CLI: `npx playwright test` (runs all tests in `tests/` by default).
  - To run a specific test file: `npx playwright test tests/example.spec.ts`.
- **Debugging:**
  - Use VS Code launch config or: `npx playwright test --debug`.
  - HTML reports are generated in `playwright-report/` after test runs. Open `index.html` for results.
- **Test Artifacts:**
  - Test results and traces are stored in `test-results/` and `playwright-report/` (both gitignored).

## Project Conventions
- **Test Structure:**
  - Use Playwright's `test.describe`, `test.beforeEach`, and `test` blocks for organization.
  - Helper functions (e.g., `createDefaultTodos`, `checkNumberOfTodosInLocalStorage`) are defined at the bottom of test files.
  - Use Playwright's locator API (e.g., `page.getByPlaceholder`, `page.getByTestId`) for element selection.
- **Test Data:**
  - Common test data (e.g., `TODO_ITEMS`) is defined as `const` arrays at the top of test files.
- **Persistence Checks:**
  - Use Playwright's `page.waitForFunction` to assert localStorage state.

## Configuration
- `playwright.config.ts` sets up parallelism, retries, browser projects (Chromium, Firefox, WebKit), and HTML reporting.
- To test against different browsers, adjust the `projects` array in the config.
- To run against a local dev server, uncomment and configure the `webServer` section.

## Patterns and Examples
- See `tests-examples/demo-todo-app.spec.ts` for advanced test patterns, including:
  - Stepwise test flows with `test.step`.
  - Use of locators for robust element selection.
  - LocalStorage assertions for app state validation.

## External Dependencies
- Main dependency: `@playwright/test` (see `package.json`).
- No custom build or start scripts are defined; tests are run directly via Playwright CLI.

## Recommendations for AI Agents
- Follow Playwright's best practices for test structure and assertions.
- Prefer using locators over CSS selectors for element targeting.
- Keep helper functions within the test file unless shared across many files.
- Do not commit files in `playwright-report/` or `test-results/`.

## Key Files and Directories
- `playwright.config.ts`: Main Playwright configuration.
- `tests/`: Main test files.
- `tests-examples/`: Example and advanced test files.
- `playwright-report/`, `test-results/`: Test artifacts (ignored by git).

---
If any conventions or workflows are unclear or missing, please provide feedback for further refinement.
