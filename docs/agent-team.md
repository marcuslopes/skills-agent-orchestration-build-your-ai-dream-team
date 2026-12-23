# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom-agent team in GitHub Copilot CLI, running in a Codespace. The Orchestrator will assign non-overlapping work, sequence dependent tasks, and verify the integrated result.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns the implementation plan into phases, delegates work with explicit file scopes, and verifies the final dashboard.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-specific implementation plan without writing code.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements dashboard code and logic, creates assigned runnable-app support such as `.vscode/launch.json`, and validates behavior and testability.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the dashboard experience and visual system, including accessibility, responsiveness, project cards, status badges, priority treatment, and clear CSS hooks.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)
