# Arthur Landim

**Senior QA Automation Engineer / SDET** in Fortaleza, Brazil. Open to remote roles.

I've worked in software quality since 2019, mostly in regulated domains: betting compliance, banking, and US payroll and taxes. I build test automation frameworks from scratch, run them as release gates in CI/CD, and test products that use LLMs.

[LinkedIn](https://www.linkedin.com/in/arthur-landim/)

## Projects

### [Playwright-ecommerce-e2e](https://github.com/L4nd1m/Playwright-ecommerce-e2e)

End-to-end tests for an open-source online shop, from login to payment, in Playwright and TypeScript.

- 31 tests with Page Objects, CSV-driven scenarios and visual regression
- The shop runs locally in Docker, so the suite doesn't depend on a shared environment
- The README documents what the tests uncovered, such as orders that fail without any message to the user

### [gps-billing-qa](https://github.com/L4nd1m/gps-billing-qa)

A billing calculation that overcharges by 26.9% on a synthetic GPS dataset, taken from root cause to fix. Written in Python with Claude Code; the [AI log](https://github.com/L4nd1m/gps-billing-qa/blob/main/intent.md) shows what I asked for and how it was checked.

- The fixed calculation matches the expected distance on all 8 driver-days
- 22 regression tests, which are themselves checked by breaking the code on purpose
- [Read the QA report](https://l4nd1m.github.io/gps-billing-qa/reports/qa_report.html)

## Selected work

This code belongs to clients, so I can describe it but not share it.

- **Playwright framework for a US payroll platform:** about 780 E2E and API specs and 152 Page Objects, running in parallel on GitHub Actions with isolated databases.
- **QA system with 7 AI agents:** built with TypeScript, Claude Code and MCP. It reads tickets, drafts test cases, generates specs, opens pull requests and writes regression reports. A person approves everything before it is published.
- **Test automation for a generative AI assistant:** answers checked against each client's knowledge base with LLM-as-a-judge and embeddings, plus end-to-end voice call tests.
- **Mobile framework for a React Native app:** Appium 2 and WebdriverIO, on Android and iOS.

## Tools

| Area | What I use |
|---|---|
| Web | Playwright, Cypress, Selenium, WebdriverIO |
| Mobile | Appium 2, BrowserStack |
| API and data | Postman, Swagger, PostgreSQL, Oracle, MySQL |
| BDD | Cucumber, SpecFlow |
| CI/CD | GitHub Actions, GitLab CI, Azure DevOps, Docker |
| AI | Claude Code, MCP, LLM-as-a-judge, embeddings |
| Languages | TypeScript, JavaScript, Java, C# |
| Reporting | TestRail, Allure, Jira |

## Education and certification

- ISTQB Certified Tester Foundation Level (CTFL), 2026
- Postgraduate degree in Applied AI Engineering, Anhanguera (in progress)
- Postgraduate degree in Software Test Automation, VINCIT, 2024
- BSc in Computer Science, IFCE

Portuguese (native) and English (fluent).
