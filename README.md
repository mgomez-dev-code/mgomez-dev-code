# Hey, I'm Mauricio Gomez

**Senior .NET Full-Stack Developer**

I build and modernize business applications, from REST APIs and relational databases to modern web frontends and cloud deployments. My focus is on maintainable architecture, reliable data access, automated testing, and practical CI/CD.

[LinkedIn](https://www.linkedin.com/in/mauricio56/)

## Featured Project — Inventory Lite

[![Portfolio CI](https://github.com/mgomez-dev-code/inventory-lite-portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mgomez-dev-code/inventory-lite-portfolio/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/Deploy-Azure-0078D4)](https://brave-forest-0309a7810.3.azurestaticapps.net/)

A full-stack inventory management application for small businesses, with product management, transactional stock movements, movement history, and an interactive inventory dashboard.

**Stack:** .NET 10 · ASP.NET Core Web API · EF Core · PostgreSQL 18 · React 19 · TypeScript · Vite

[**Explore the repository**](https://github.com/mgomez-dev-code/inventory-lite-portfolio) · [**Try the live demo**](https://brave-forest-0309a7810.3.azurestaticapps.net/)

[![Inventory Lite — inventory dashboard and product table](https://raw.githubusercontent.com/mgomez-dev-code/inventory-lite-portfolio/main/docs/screenshots/inventory-overview.png)](https://brave-forest-0309a7810.3.azurestaticapps.net/)

- **Architecture:** Clean Architecture, dependency injection, and transactional stock operations with concurrency protection.
- **Quality:** Unit, integration, and end-to-end testing with xUnit, Vitest, React Testing Library, and Playwright.
- **Delivery:** GitHub Actions CI/CD, Azure App Service, Azure Static Web Apps, and PostgreSQL hosted on Aiven. Live deployment is managed separately from the public repository's independent CI.

_The live demo runs on free-tier infrastructure. The first request after inactivity may take longer, and shared demo data is reset daily._

## More Projects

### Backend & .NET

| Project                                                                   | Engineering focus                                                                        | CI                                                                                                                                                                                                    |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [MinimalTodos](https://github.com/mgomez-dev-code/minimal-todos)          | .NET 9 Minimal API, dependency injection, validation, pagination, and xUnit tests.       | [![CI](https://github.com/mgomez-dev-code/minimal-todos/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/mgomez-dev-code/minimal-todos/actions/workflows/dotnet.yml)           |
| [AsyncAwaitFanOut](https://github.com/mgomez-dev-code/async-await-fanout) | .NET 8 async orchestration, bounded concurrency, timeouts, and partial success handling. | [![CI](https://github.com/mgomez-dev-code/async-await-fanout/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/mgomez-dev-code/async-await-fanout/actions/workflows/dotnet.yml) |
| [WordFinder](https://github.com/mgomez-dev-code/word-finder)              | .NET 8 class library, matrix search, algorithmic efficiency, and xUnit tests.            | [![CI](https://github.com/mgomez-dev-code/word-finder/actions/workflows/dotnet.yml/badge.svg?branch=main)](https://github.com/mgomez-dev-code/word-finder/actions/workflows/dotnet.yml)               |

### React & Frontend

Focused React 19 and TypeScript demos, built with Vite and deployed on Vercel.

| Project                                                                                                      | Engineering focus                                                             | Live demo                                                         |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [React Shopping List](https://github.com/mgomez-dev-code/react-shopping-list)                                | Context, reducer-based state management, local persistence, and Tailwind CSS. | [Open demo](https://react-shopping-list-mgomez.vercel.app/)       |
| [React Data Fetch + useMemo](https://github.com/mgomez-dev-code/react-data-fetch-memo)                       | API data fetching, derived state, filtering, and memoization.                 | [Open demo](https://react-data-fetch-memo.vercel.app/)            |
| [React Render Memo Demo](https://github.com/mgomez-dev-code/react-render-memo-demo)                          | Render behavior, React.memo, and useCallback.                                 | [Open demo](https://react-render-memo-demo.vercel.app/)           |
| [React Expensive Calculation + useMemo](https://github.com/mgomez-dev-code/react-expensive-calculation-memo) | Expensive computations and memoization of derived values.                     | [Open demo](https://react-expensive-calculation-memo.vercel.app/) |

## Core Tech Stack

| Area             | Technologies                                             |
| ---------------- | -------------------------------------------------------- |
| Backend          | C#, .NET, ASP.NET Core, REST APIs, Entity Framework Core |
| Frontend         | React, Angular, Vue.js, TypeScript                       |
| Databases        | SQL Server, PostgreSQL                                   |
| Testing          | xUnit, Moq, Vitest, React Testing Library, Playwright    |
| Cloud & Delivery | Azure, GitHub Actions, Azure DevOps, CI/CD               |
