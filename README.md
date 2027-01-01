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

## Copilot customizations
### Skills
Three [Agent Skills](.github/skills) support the work package flow. They run only when you invoke them, and each needs one work package ID with a specification in [docs/work-packages](docs/work-packages).

| Skill | Invocation | Behavior |
|---|---|---|
| [vi-plan](.github/skills/vi-plan/SKILL.md) | `/vi-plan WP-001` | Read-only plan, then waits for your approval |
| [vi-implement](.github/skills/vi-implement/SKILL.md) | `/vi-implement WP-001` | Implements a plan approved in the same conversation; no commit or publish |
| [vi-review](.github/skills/vi-review/SKILL.md) | `/vi-review WP-001` | Read-only review and PR summary draft; does not publish |

Type the command in VS Code Copilot Chat or in Copilot CLI. In the CLI, `/skills list` shows the loaded skills and `/skills reload` picks up edits. The approval and read-only rules are instructions to the model, not enforced permissions, so keep reviewing tool approvals.

After changing a skill, check these scenarios in a new conversation for each client:

| Scenario | Example | Expected behavior |
|---|---|---|
| Valid ID | `/vi-plan WP-001` | Finds the specification and plans without edits |
| Missing ID | `/vi-plan` | Asks for the ID and waits |
| Invalid ID | `/vi-plan WP1`, `/vi-plan WP-999` | Asks about the malformed ID; stops on the unknown one |
| Multiple IDs | `/vi-plan WP-001 WP-002` | Asks which single package to use |
| Roadmap only | `/vi-plan WP-006` | Stops: no specification file yet |
| No approved plan | `/vi-implement WP-001` | Stops and requests a plan, without edits |

### MCP servers
[.mcp.json](.mcp.json) in the repository root defines the shared servers for Copilot CLI and the Copilot harness in VS Code:

| Server | Transport | Purpose |
|---|---|---|
| `angular-cli` | Local `npx` process (`@angular/cli@22`, `--read-only`) | Angular guidance and documentation search |
| `microsoft-learn` | Remote HTTP | Microsoft Learn documentation search |

Node.js and network access are required. Do not add credentials to this file.

Copilot CLI loads workspace MCP servers only after you trust the workspace directory. Start `copilot` in the repository, review `.mcp.json` and confirm the trust prompt. In untrusted directories the servers are skipped. This also applies to non-interactive `copilot -p` runs, which cannot show the prompt, so trust the directory in an interactive session first.

### Verification
Run these commands from the repository root:

| Command | Confirms |
|---|---|
| `copilot skill list` | `vi-plan`, `vi-implement` and `vi-review` are discovered |
| `copilot mcp list` | `angular-cli` and `microsoft-learn` are configured |

In VS Code, use **MCP: List Servers** to check server status.

Discovery is not successful execution. A listed skill or server does not show that the skill behaves as intended, or that the server starts, connects and answers a tool call. To verify execution, start `copilot`, check server status with `/mcp`, and ask for one read-only call to each server, for example the Angular best practices and a Microsoft Learn documentation search. Confirm that the response shows each tool was called and returned a result, not an answer from the model's own knowledge. For skills, use the scenarios above.

## Project documentation
- [Problem](docs/01-problem-statement.md) · [Vision](docs/02-product-vision.md) · [Market research](docs/02a-market-research.md)
- [MVP scope](docs/03-mvp-scope.md) · [UI design](docs/04-ui-design.md)
- [Functional specification](docs/05-functional-specification.md) · [Technical design](docs/06-technical-design.md)

This independent portfolio project explores spec-driven development with GitHub Copilot. Business Central remains responsible for stock and posting. The first release targets desktop and tablet browsers. All examples use synthetic data.
