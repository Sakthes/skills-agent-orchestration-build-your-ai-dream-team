# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; creates phases, assigns file scopes, delegates work, and verifies the integrated dashboard. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan without writing code. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, responsive layout, information hierarchy, interaction flow, and Project Pulse visual design. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the assigned application code and required support configuration with clear, testable behavior and validation. | `.github/agents/coder.agent.md` |
