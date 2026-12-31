# Visual Inventory
Read docs/07-implementation-plan.md, the assigned work package and its linked requirements before work. Read the relevant scoped instructions even when automatic matching is unavailable. Use English for project files, original source, synthetic examples and localized UI strings.

Work in two phases. First inspect without edits, identify risks and tests, propose a bounded plan and wait for explicit human approval. After approval implement only that package, run checks, fix regressions and report actual evidence. Pause for material scope changes, new architecture, new external libraries outside the agreed stack or a business rule requiring a decision. Never change acceptance criteria just to make a test pass.

Use the shared InventoryApi contract. Keep mock data isolated. BC owns business validation and posted inventory. Do not copy private reference code or configuration. Never include credentials, tenant or machine identifiers, or customer data. No production writes. The owner controls Git commits, push, publication and merges unless explicitly delegated. Finish with changed files, tests run, unresolved risks and a suggested Conventional Commit.
