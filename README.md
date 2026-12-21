# 📂 QA Automation Case Studies — Web, Mobile & Desktop Suites Built for an Employer

![Cypress](https://img.shields.io/badge/Cypress-15-17202C?style=for-the-badge&logo=cypress&logoColor=white)
![Appium](https://img.shields.io/badge/Appium-3.8-EA5906?style=for-the-badge&logo=appium&logoColor=white)
![k6](https://img.shields.io/badge/k6-Load%20Testing-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
[![AI Governance](https://img.shields.io/badge/AI%20Governance-ACF-blueviolet?style=for-the-badge)](https://github.com/Kal9941/agents-context-framework)

> **1,412 tests · 3 private suites** · a web CRM platform (1,190), a native Android app (198) and a legacy Windows ERP (24) · this repository describes the work; the source code belongs to the employer and is not published.

---

## ⚡ Executive Summary

| Suite | Stack | Tests | Headline result |
| :--- | :--- | ---: | :--- |
| [Web CRM platform](#1--web-crm-platform--e2e-api-contracts--load) | Cypress 15 · k6 · Zod · Jira | 1,190 | Every spec runs offline on recorded mocks or against the live backend without code changes; weekly mock drift check |
| [Native Android app](#2--native-android-app--jetpack-compose) | Appium 3.8 · UiAutomator2 · WebdriverIO · Cucumber | 198 | No XPath in the suite; full regression: 187 of 193 executions passed, the 6 failures traced to data, emulator load and a backend outage |
| [Legacy Windows ERP](#3--legacy-windows-erp--win32--delphi-vcl) | Appium Windows Driver · WebdriverIO · Cucumber | 24 | Reference spec down from 4m18s to 1m55s; prices on screen checked against an independent calculation model |

All three suites are governed by the [Agents Context Framework](https://github.com/Kal9941/agents-context-framework): AI coding agents work under written, linted rules with a hot/cold project memory (startup context 80% to 90% smaller in these projects).

---

## 1 · Web CRM platform — E2E, API contracts & load

**Context:** a B2B omnichannel customer-service platform and CRM (React SPA + REST API), used by teams that answer customers over messaging channels.

| Capability | Implementation | Result |
| :--- | :--- | :--- |
| **Test volume** | 4 direct API contract suites + 12 UI suites | **1,190 tests** (532 API, 658 UI) |
| **Hybrid mock mode** | Strategy Pattern base class: `USE_MOCKS=true` replies from fixtures, `false` passes through to the live backend | The same spec runs offline in CI or against the real API |
| **Contract stability** | Runtime **Zod** schemas on intercepted payloads + a scheduled job that re-records fixtures from the live API and compares their shape | Drift between mocks and the real API is reported every week |
| **Failure diagnosis** | 9-category failure classifier, token masking, sanitized DOM snapshot | Each failure arrives with its category and a navigable snapshot of the page |
| **Performance SLA** | k6 scripts for login, dashboard and queue endpoints | The run fails when p95 goes above 500 ms (800 ms for login) |
| **Route coverage audit** | Script that scans the backend controllers | Every registered route is checked against the specs that cover it |
| **Permissions** | Two-sided RBAC checks: the API refuses and the UI hides | Each permission proven in both directions |
| **Team workflow (Jira)** | Scrum sprints in Jira: stories refined and validated against their acceptance criteria; defects filed with evidence and steps to reproduce; automated scenarios linked to their Jira issues | Every test traces back to the story or defect it covers |

```mermaid
graph TD
    RUN[Cypress runner / CI matrix: one job per spec] --> MODE{USE_MOCKS?}
    MODE -->|true| MOCK[Strategy Pattern mocks: fixture reply]
    MODE -->|false| LIVE[Live backend]
    MOCK --> ZOD[Zod runtime contracts]
    FAIL[fail hook] --> CLS[9-category classifier] --> ART[sanitized DOM · structured failure log]
    DRIFT[weekly job] -->|re-record + compare shape| MOCK
```

**Areas covered:** authentication and session, permissions matrix, dashboards, conversation queue and routing, chat (attachments, 24-hour messaging window, templates, reactions), customer records, domain records, visual automation builder, plus direct contracts for every backend module.

---

## 2 · Native Android app — Jetpack Compose

**Context:** a field-sales CRM for Android (Kotlin Multiplatform + Jetpack Compose), tested end to end on an emulator against its real backend.

| Capability | Implementation | Result |
| :--- | :--- | :--- |
| **Compose locators** | `testTagsAsResourceId = true` in the app build → `Modifier.testTag` read as a native `resource-id` | No XPath anywhere in the suite; selectors survive recomposition |
| **State isolation** | `terminateApp` + `pm clear` + storage check via `run-as` before each scenario | Every scenario starts from an app with empty database, preferences and cache |
| **Coverage** | 9 Gherkin features | **198 scenarios** |
| **Full regression** | Feature-by-feature run on the emulator | 187 of 193 executions passed; the 6 failures traced to test data, emulator load and a backend outage |
| **Defects found** | App and backend findings logged with evidence | 16 findings recorded, 3 of them confirmed app bugs or regressions |
| **Failure observability** | Failure screenshot + full `page-source.xml` + category | Each failure arrives with the screen, the UI hierarchy and its category |

```mermaid
graph TD
    WDIO[WebdriverIO 10 + Cucumber] --> APP[Appium 3.8] --> UIA2[UiAutomator2] --> AVD[Android emulator]
    HOOK[beforeScenario] --> KILL[terminateApp] --> CLEAR[pm clear + storage check] --> START[activateApp]
    COMP[Compose Modifier.testTag] --> RES[resource-id] --> POM[Page Objects]
```

**Areas covered:** login and session, visits with geolocation check-in, reports, team chat, electronic timesheet with offline queue, professional contacts, office staff, locations with postal-code lookup, navigation and settings.

---

## 3 · Legacy Windows ERP — Win32 / Delphi VCL

**Context:** a desktop ERP written in Delphi (VCL) on a Firebird database, where controls expose no automation IDs and dialogs open as separate top-level windows.

| Capability | Implementation | Result |
| :--- | :--- | :--- |
| **Fast input on VCL forms** | `windows: keys` typing + activation by bounding rectangle, instead of XPath tree walks that cost 6–20 s per lookup | Reference spec down from **4m18s to 1m55s**; ~5 ms per typed field |
| **Locators without AutomationId** | Physical clicks on bounding rectangles, Win32 title matching and stable `Name` properties | Every scenario reaches its controls without a recorded handle |
| **Top-level modals** | Win32 P/Invoke bridge (PowerShell, Base64-streamed) enumerates window handles and reattaches the session | Login, modal and main windows driven even though Windows creates them separately |
| **Database locks** | Reaper for orphaned processes + read-only database connections | A crashed run does not leave the database locked for the next one |
| **Calculation oracle** | Expected prices computed from raw parameters read from the database (read-only) | 7 scenarios check the screen against the model, not against the screen |
| **Real defects found** | Defect scenarios tagged `@bug`, kept out of the default run | 2 ERP defects reproduced and documented as red-on-purpose scenarios |
| **CI** | Self-hosted Windows runner with an interactive desktop session; runs queued, never parallel | One physical desktop, no fights over mouse and keyboard |

```mermaid
graph TD
    WDIO[WebdriverIO 10 + Cucumber] --> APP[Appium + Windows Driver] --> ERP[Delphi VCL process]
    APP --> PS[PowerShell P/Invoke bridge] --> HWND[EnumWindows / GetWindowRect] --> TOP[top-level window switch]
    WDIO --> DB[read-only DB connection] --> ORA[calculation model]
```

**Areas covered:** login (including reconnection after a hard kill and a virtual keyboard), work orders, order entry, stock entry and invoice import, pricing engine.

---

## 🔒 Why there is no code here

These suites were written as an employee, against the employer's products, backend and data. Under the Brazilian Software Law (Lei 9.609/98, art. 4), that code belongs to the employer, and my privacy commitments cover any data the tests touch. The repositories are private; this page keeps only architecture, decisions and measured results, without company, product or customer names. The same techniques are public in my [Playwright](https://github.com/Kal9941/playwright-e2e-portfolio), [Selenium](https://github.com/Kal9941/selenium-java-cucumber-suite) and [Cypress](https://github.com/Kal9941/qa-cypress-portfolio) portfolios, which run against public demo applications.

---

## 👤 Author

**Klismam Monteiro** — QA Automation Engineer
* **LinkedIn:** [klismam-monteiro](https://www.linkedin.com/in/klismam-monteiro-17bb37201)
* **GitHub:** [@Kal9941](https://github.com/Kal9941)
* **Email:** [klismammonteiro1994@gmail.com](mailto:klismammonteiro1994@gmail.com)

**License:** text and diagrams only; the source code of these suites belongs to the employer and is not published.
