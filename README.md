# Visual Inventory
A browser-based visual workspace for Microsoft Dynamics 365 Business Central. Warehouse staff can explore the design for bin contents, stock movements and physical counts.

**Status** — Design and implementation planning. The interactive [prototype](docs/design/Visual-Inventory-Prototype-v2.html) uses fictional data. Download the HTML file and open it locally. Changes disappear on reload. Live BC integration and the hosted demo are planned.

## Frontend development
The Angular application in [frontend](frontend) is currently an empty shell with one smoke test.

Requirements: Node.js 26.13.0 (pinned in `frontend/.nvmrc`) and npm 11 (developed with 11.20.0).

Run all commands from `frontend/`:

| Command | Purpose |
|---|---|
| `npm ci` | Install the locked dependencies |
| `npm start` | Serve the app at http://localhost:4200 |
| `npm run lint` | Run ESLint |
| `npm run format:check` | Check formatting (`npm run format` applies it) |
| `npm run test:ci` | Run Vitest once (`npm test` watches) |
| `npm run build` | Create the production build in `frontend/dist/` |

[GitHub Actions](.github/workflows/ci.yml) runs install, lint, format check, tests and build on pull requests and pushes to `main`. It uses no Business Central secrets and deploys nothing.

## Project documentation
- [Problem](docs/01-problem-statement.md) · [Vision](docs/02-product-vision.md) · [Market research](docs/02a-market-research.md)
- [MVP scope](docs/03-mvp-scope.md) · [UI design](docs/04-ui-design.md)
- [Functional specification](docs/05-functional-specification.md) · [Technical design](docs/06-technical-design.md)

This independent portfolio project explores spec-driven development with GitHub Copilot. Business Central remains responsible for stock and posting. The first release targets desktop and tablet browsers. All examples use synthetic data.
