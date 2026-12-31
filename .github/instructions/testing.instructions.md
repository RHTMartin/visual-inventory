---
applyTo: "frontend/**/*.spec.ts,e2e/**,bc-test-extension/**"
---
# Tests
Use red-green-refactor for rules, stores and API behavior. Confirm each new test fails for the intended reason. UI iteration may start with a prototype. Cover agreed interactions before handoff. Use Vitest, Angular TestBed, Playwright and AL tests as appropriate. Use deterministic fixtures and controlled clocks for polling. Assert state and side effects, including failures. Keep browser security enabled. Separate mock CI results from local BC evidence. Never silently skip or weaken a failing test.
