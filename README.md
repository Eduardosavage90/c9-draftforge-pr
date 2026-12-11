# C9 DraftForge Pro

**Category 2 (LoL): Macro Scouting & Modular Hard Fearless Draft Management System** built with JetBrains tools for the **Cloud9 x JetBrains: Sky's The Limit Hackathon 2026**.

## Live Deployment & Repository
- **Live Web Application:** https://c9-draftforge-pro.vercel.app
- **Source Repository:** https://github/com/Eduardosavage90/c9-draftforge-pr
- **Riot Data Dragon CDN:** Live patch synchronization and official champion portraits

## Key Capabilities
- **Hard Fearless Draft Engine (`Bo3` / `Bo5`):** Enforces tournament pick/ban order and globally locks champions picked in previous games across the series.
- **Live Draft Winrate Impact:** Recalculates Blue/Red win probability (`%`), damage split (`AD/AP/HYB`), and top 4 AI Coach recommendations after every pick or ban.
- **Data-Backed Opponent Macro Scouting:** Surfaces sample-backed (`n=22..28` matches) Game 1 tendencies, Fearless Game 3/4 winrate drops, jungle pathing, early objective setups, and actionable anti-strat playbooks.
- **Automated Test Suite:** Verified with `node --test tests/engine.test.js` (`npm test`).

## JetBrains Workflow & Tooling Evidence
- **JetBrains WebStorm / IntelliJ IDEA (`.idea/`):** Configured module layout, ES module resolution, and integrated Node.js test runner (`npm test`).
- **JetBrains AI Coding Agent Junie (`.junie/guidelines.md`):** Guided deterministic Hard Fearless Draft lockout rules, schema-consistent scouting datasets, and automated unit test verification.
