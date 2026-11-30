![RetailCore — product showcase](assets/branding/retailcore-banner.svg)

[Türkçe](README.md)

# RetailCore

**AI-Powered Multi-Tenant Retail ERP & SaaS Platform**

Smart Retail Management and Decision Support Platform

RetailCore is an independent B2B SaaS platform in development for single-store and multi-branch retailers. It brings together inventory, sales and procurement information so retail teams can decide when to purchase stock or redistribute it across stores.

## What retail teams can do

| Business need | With RetailCore |
| --- | --- |
| Coordinate multiple companies and branches | Work across companies and stores. Use a central dashboard to track sales, inventory and pending work. |
| Act before shelves run empty or products expire | Track warehouse balances, inventory movements, batches, stock counts and expiration alerts. |
| Follow checkout and returns | Use a barcode-driven demo POS and see how sales and returns affect stock. |
| Reduce delays in purchasing and transfers | Follow supplier, approval, order and receipt records. See dispatches and in-transit stock between branches. |
| Put sales volume in the context of profitability | Review net sales, tax, gross profit and expenses. Export reports as CSV, Excel and PDF. |
| Base stock decisions on past demand | Review 7-, 14- and 30-day demand forecasts. Approve a purchase or transfer recommendation to create a draft. |
| Manage responsibilities and track operations | Assign roles and work locations. Review audit records and system health. |

## Screens from the running product

Captured from the local MVP with synthetic Demo Market data. The application is shown in Turkish.

<table>
  <tr><td width="50%"><img src="assets/screenshots/01-product.png" alt="Product overview"><br><b>Product overview</b></td>
  <td width="50%"><img src="assets/screenshots/02-dashboard.png" alt="Central dashboard"><br><b>Central dashboard</b></td></tr>
  <tr><td width="50%"><img src="assets/screenshots/03-inventory.png" alt="Inventory management"><br><b>Inventory management</b></td>
  <td width="50%"><img src="assets/screenshots/04-pos.png" alt="Demo POS"><br><b>Demo POS</b></td></tr>
  <tr><td width="50%"><img src="assets/screenshots/05-finance.png" alt="Financial analysis"><br><b>Financial analysis</b></td>
  <td width="50%"><img src="assets/screenshots/06-forecast.png" alt="Demand forecast"><br><b>Demand forecast</b></td></tr>
</table>

## Technology showcase

![Java 21, Spring Boot, React, PostgreSQL, Python, Docker](assets/branding/technology-badges.svg)

| Area | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA |
| Frontend | React, TypeScript, Tailwind CSS, Vite |
| Data | PostgreSQL, Flyway |
| Forecasting | Python, FastAPI, scikit-learn |
| Delivery and monitoring | Docker, GitHub Actions workflows, Nginx, Prometheus, Grafana |
| Quality | JUnit, Testcontainers, Pytest, Vitest, Playwright, k6 |

## Selected engineering samples

These four short excerpts are illustrative examples written for the showcase.

- [Spring Boot REST Controller](code-samples/rest-controller.md) — HTTP 201, validation and the service boundary.
- [Java DTO and validation](code-samples/dto-validation.md) — declarative input constraints.
- [React and TypeScript](code-samples/react-typescript.md) — typed loading, empty and populated states.
- [JUnit unit test](code-samples/junit-validation.md) — valid input and boundary cases.

## Development status

A working local MVP. The latest staff-management and application verification passed 25 Java tests, 4 Vitest tests and 4 Playwright tests. The latest complete local ML suite passed 8 Pytest tests. Demo POS receipts have no fiscal validity. Full offline POS, a live external ERP/POS connection and production deployment remain unverified.

## Intellectual property

RetailCore is an independently developed B2B SaaS platform. This repository exists solely to showcase the product and selected technical examples. The application source code remains private for commercial development. All rights to RetailCore's original content are reserved.
