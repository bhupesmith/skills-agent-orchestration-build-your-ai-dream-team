# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the following custom agent team for Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Designer, and Coder; divides the work into dependency-aware phases, delegates explicit file scopes, and verifies that the integrated dashboard works together. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces a practical, file-specific plan without writing code. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Creates the Project Pulse dashboard's UI/UX, accessibility, information hierarchy, responsive layout, styling, project cards, status badges, and priority treatment. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard and runnable-app support within assigned file scopes, following repository patterns and validating behavior. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
