# Project Pulse implementation plan

## Summary

Build a small, static dashboard that shows contributors each project's owner, status, recent activity, priority or risk, and a short summary. Use data-driven project cards and a polished, accessible, responsive layout. The existing `app/` directory is empty.

## File ownership

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Semantic dashboard markup and client-side data loading and rendering. |
| `app/styles.css` | Designer | Responsive layout, visual hierarchy, cards, badges, accessibility, and agreed CSS hooks. |
| `app/project-data.json` | Coder | Valid sample project data matching the agreed contract. |
| `.vscode/launch.json` | Coder | Runnable **Run Project Pulse Dashboard** configuration. |
| `docs/final-handoff.md` | Assigned handoff writer | Later exercise handoff, after validation; not part of this planning task. |

The Orchestrator coordinates phases and reviews integration. The Planner provides this plan. No two agents edit the same file concurrently.

## Ordered implementation steps

### 1. Agree on the interface

**Owners:** Orchestrator, Designer, Coder. **Files:** none.

- Agree on card structure, status and priority labels, CSS hooks, responsive behavior, and loading, empty, and error states.
- Use a top-level `projects` array. Each project has string fields `name`, `owner`, `status`, `recentActivity`, and `priority`; add a `summary` string for the contributor-friendly summary.
- Agree on `.dashboard` and `.project-card` plus any additional hooks before parallel implementation. Status and priority must remain understandable without color alone.

### 2. Implement in parallel

**Designer — `app/styles.css`:** Create the agreed visual system and accessible responsive styling. Include `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`; support readable text, visible focus, contrast, long content, and narrow screens.

**Coder — `app/index.html`, `app/project-data.json`, `.vscode/launch.json`:**

- Create multiple illustrative projects with all agreed fields.
- Create a page titled **Project Pulse** that references `styles.css` and fetches `project-data.json`. Render visible cards from the data, including all fields and summaries. Use semantic markup and safe text insertion rather than treating project data as HTML.
- Check HTTP response and JSON errors; show understandable loading, empty, and error states.
- Create strict JSON launch configuration named **Run Project Pulse Dashboard**. Set `cwd` to `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and configure `serverReadyAction` to open `http://localhost:%s/index.html`. Select a supported debug configuration and readiness pattern that actually detects the Python server output.

### 3. Integrate and validate

**Owners:** Orchestrator coordinates; Designer and Coder fix only their assigned files.

- Combine the outputs and check that markup and CSS hooks match. Resolve any interface changes sequentially with the affected owner.
- Run the validation below, record actual results and remaining limitations, and stop the preview server.
- For the later exercise handoff, include agent contributions, app paths, launch configuration, validation results, and remaining risks in `docs/final-handoff.md`.

## Dependencies and ordering

- The interface agreement precedes both implementation tasks.
- Designer's stylesheet and Coder's three files can run **in parallel** after the agreement; their file scopes do not overlap.
- Runtime integration and end-to-end validation must follow both tasks. Corrections and revalidation are sequential when they affect the shared interface.
- The final handoff follows validation. The learner controls any staging, committing, or pushing.

## Edge cases and risks

- Missing or invalid JSON, failed HTTP requests, a missing/non-array `projects` value, and an empty array must not produce a blank or misleading dashboard. Handle missing individual fields with clear fallbacks; preserve other usable cards.
- Unknown status or priority values need readable neutral styling. Long names and summaries must wrap without overflow.
- Project text may contain HTML-like characters: display it as text.
- Direct `file://` opening may prevent JSON fetches; use the HTTP preview.
- Port 5500 may already be occupied. Report the conflict rather than silently opening a different service.
- VS Code debugger support and Python server output capture are environment-dependent. Verify the actual readiness match, browser opening, and server termination; a syntactically valid launch file alone is insufficient.
- Codespaces may require forwarding port 5500; keep visibility private. Python's HTTP server is for preview, not production.

## Validation expectations

1. Parse both JSON files with `python3 -m json.tool`; verify the data schema and multiple complete projects.
2. In VS Code, select **Run Project Pulse Dashboard** and start it. Confirm the browser opens the dashboard's `index.html`, not a directory listing, and that stopping the session stops the server. In Codespaces, verify the forwarded URL if needed.
3. Confirm each card reflects its JSON record, including name, owner, status, recent activity, priority, and summary. Change a sample value and reload to verify the UI is data-driven.
4. Exercise empty, malformed, missing-field, unknown-label, and failed-fetch cases using temporary test data or browser tooling; restore the intended sample data afterward.
5. Check desktop and narrow viewport layouts, keyboard navigation and focus, semantic headings, readable contrast, and status meaning without color. Check browser console and network requests for errors.
6. Confirm required selectors and launch settings are present. Exercise workflow checks are primarily file and phrase checks, so they do not replace runtime validation.

## Assumptions and open questions

- Sample projects and the `summary` field are proposed because real project content and summary format are unspecified. Confirm before replacing them with real data.
- The initial dashboard is read-only, with no backend, filtering, or editing. Confirm whether those features are needed later.
- Confirm the target VS Code/Codespaces environment supports the selected launch debugger and automatic browser opening; treat failures as blockers rather than claiming success.

## References

- [Project brief](../.github/project-pulse-brief.md) and [build exercise](../.github/steps/3-step.md)
- [VS Code launch configuration and server readiness](https://code.visualstudio.com/docs/debugtest/debugging-configuration)
- [Fetch error handling](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Python HTTP server](https://docs.python.org/3/library/http.server.html)
- [Codespaces port forwarding](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace)
