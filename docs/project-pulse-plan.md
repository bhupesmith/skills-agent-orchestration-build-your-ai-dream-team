# Project Pulse implementation plan

## Summary and goal

Project Pulse is a small static dashboard that helps Mona's contributors quickly understand the team's active work. The dashboard must provide a clear overview of project names and owners, current status, recent activity, and priority or risk level in a polished, accessible, responsive layout.

The implementation will create the static app in `app/index.html`, `app/styles.css`, and `app/project-data.json`, plus `.vscode/launch.json`. The result must open directly at `http://localhost:<port>/index.html` through the VS Code configuration **Run Project Pulse Dashboard**, rather than showing a server directory listing.

## Ordered implementation phases

1. **Confirm the dashboard contract**
   - The Orchestrator reviews the brief, agent conventions, and existing repository structure.
   - Record the required data fields, HTML hooks, CSS hooks, launch behavior, and validation checks.

2. **Define the project data**
   - The Coder owns `app/project-data.json`.
   - Create a top-level `projects` array with at least one representative project, preferably multiple projects covering different statuses and priorities.
   - Give every project `name`, `owner`, `status`, `recentActivity`, and `priority` values.
   - Keep values contributor-friendly and deterministic so the dashboard is easy to test.

3. **Define the design and markup structure**
   - The Designer owns the visual design and contributes the information hierarchy and accessibility specification for `app/index.html` and `app/styles.css`.
   - The Coder owns implementation in `app/index.html` and may create the initial semantic structure needed to consume the JSON.
   - Establish the exact dashboard title, metadata labels, card structure, status badge treatment, priority treatment, loading or error state, responsive breakpoints, keyboard behavior, and color choices.

4. **Implement the dashboard in separate file scopes**
   - The Coder implements `app/index.html` and the JSON-loading/rendering behavior.
   - The Designer implements `app/styles.css` with `.dashboard` and `.project-card` selectors and a polished responsive layout.
   - The Coder and Designer remain within their assigned files, with the Orchestrator resolving any shared markup or hook ambiguity before implementation.

5. **Configure the runnable preview**
   - The Coder owns `.vscode/launch.json`.
   - After the app files have stable names and paths, add a strict-JSON launch configuration named **Run Project Pulse Dashboard**.
   - Serve `cwd` as `${workspaceFolder}/app`, execute `python3 -m http.server 5500`, and use `serverReadyAction` to open `http://localhost:%s/index.html`.

6. **Integrate and validate**
   - The Orchestrator verifies that markup hooks match the CSS, JSON fields match rendered labels, and the launch URL reaches `index.html`.
   - Run the smallest JSON, static structure, and browser checks described below.
   - Report any remaining risk or open question; no implementation step should stage, commit, or push changes unless the learner explicitly requests git operations.

## Explicit file assignments

| File | Primary owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder | Create the exact title `Project Pulse`, reference `styles.css`, load or fetch `project-data.json`, render a visible card for each project, use `.project-card` for each card, and display `status`, `recentActivity`, and `priority`. Include semantic headings, labels, and an explicit state for loading or data failure. |
| `app/styles.css` | Designer | Create the `.dashboard` and `.project-card` selectors; add project card spacing, status badges, priority cues, rounded corners, shadows, readable typography, contrast, and a responsive layout. Avoid changing HTML structure unless the Orchestrator explicitly updates the shared assignment. |
| `app/project-data.json` | Coder | Create strict JSON with a top-level `projects` array. Each project must contain `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Create strict JSON with no comments and a **Run Project Pulse Dashboard** launch configuration. Set `cwd` to `${workspaceFolder}/app`, use `python3 -m http.server 5500`, and open `http://localhost:%s/index.html` through `serverReadyAction`. |

The Orchestrator may delegate design guidance to the Designer and implementation details to the Coder, but it must not silently expand file ownership. `docs/project-pulse-plan.md` is planning documentation only and is not part of the implementation file scopes.

## Designer responsibilities

- Establish visual hierarchy and decide how project name, owner, status, recent activity, and priority are emphasized.
- Create visible project cards and clear status-badge and priority treatments.
- Define an accessible palette, readable type scale, focus states, and sufficient contrast.
- Make the dashboard responsive without clipping, overlap, or horizontal scrolling at normal mobile and desktop widths.
- Use deterministic CSS hooks `.dashboard` and `.project-card`.
- Add border-radius, box-shadow, and clear spacing to make the first view recognizable as a polished Project Pulse dashboard.
- Validate the design with a keyboard and text-only pass and report tradeoffs, files touched, and validation recommendations.

## Coder responsibilities

- Implement the three app files and `.vscode/launch.json` within the assigned scopes.
- Use semantic HTML and simple, explicit JavaScript or static markup appropriate to the environment.
- Render project cards from `project-data.json`; do not hand-code project names that should come from the data.
- Handle missing or malformed project data without silently failing, using an informative visible error or fallback.
- Keep control flow predictable and avoid adding dependencies or build tooling not required by the brief.
- Implement strict launch configuration JSON and confirm the server root and open URL.
- Report changed files, validation results, and remaining risks.

## Dependencies

- `app/index.html` depends on `app/styles.css` and `app/project-data.json` existing at the app-relative paths.
- The card markup and CSS selectors are shared integration contracts: HTML must provide the hooks the stylesheet and card rendering expect.
- `app/project-data.json` should be finalized before browser validation, though the Coder may create it alongside the HTML structure if its field names remain fixed.
- `.vscode/launch.json` depends on `app/index.html` being present and should point to the app directory rather than the repository root.
- Launch validation depends on port 5500 being available and Python 3 being installed.
- Final integration validation depends on all four implementation files being complete.

## Parallel work decisions

- The Coder may create `app/project-data.json` while the Designer develops `app/styles.css`, because the JSON and CSS have non-overlapping file scopes and the data field contract is already fixed.
- The Coder may create `app/index.html` in the same parallel batch if the card DOM contract is agreed first; the Designer must then style the agreed hooks, not invent a second card structure.
- The Coder owns the launch configuration and can draft `.vscode/launch.json` after the app paths are fixed, while final browser review is still pending.
- Documentation review or the final handoff can happen only after implementation evidence is available.

## Work that must remain sequential

1. Fix the data contract before card rendering or styling logic depends on it.
2. Agree the HTML card hooks before parallel HTML/CSS implementation proceeds.
3. Complete `app/index.html`, `app/styles.css`, and `app/project-data.json` before launch and end-to-end browser validation.
4. Complete the app files before drafting or finalizing `.vscode/launch.json` behavior against `index.html`.
5. Complete integration validation before any final handoff or git operation.

If markup and styling ownership overlap, the Orchestrator must resolve the HTML contract and integrate the work in one sequential pass instead of allowing simultaneous edits to the same file.

## Edge cases

- JSON may contain no projects, duplicate project names, missing fields, unexpected priority values, or malformed JSON. The UI should communicate this clearly rather than render blank cards or crash silently.
- Long project names, owner names, or recent-activity text must wrap and remain readable.
- Status and priority values may contain more than one word and should remain legible on narrow screens.
- Low-data and long-data states should not break card alignment or the first responsive breakpoint.
- The launch server may encounter port 5500 conflicts or missing Python 3. Validation should report the actual launch failure and not assume success.
- Opening a server URL must land on `index.html`, not `/` or a directory listing.
- Fetching JSON from a local file without a server may be blocked by browser rules; the launch configuration and a preview server are the expected execution path.
- The dashboard should remain understandable without hover or color alone: status and priority text must accompany badge styling.
- Accessibility: use semantic headings and labels, preserve readable contrast, avoid relying on mouse interaction, and ensure focus styles remain visible.

## Validation expectations

- Parse `app/project-data.json` as JSON and verify a top-level `projects` array.
- Verify every project has exactly or at least `name`, `owner`, `status`, `recentActivity`, and `priority`; required values must be non-empty strings.
- Verify `app/index.html` contains the exact title `Project Pulse`, references `styles.css`, references or fetches `project-data.json`, and uses `project-card` as the card class.
- Verify rendered output includes visible project names and owner/status/recent activity/priority values rather than only raw JSON.
- Verify `app/styles.css` contains `.dashboard` and `.project-card`, plus visible `border-radius`, `box-shadow`, and responsive CSS for multiple viewport widths.
- Verify `.vscode/launch.json` parses as strict JSON and contains the exact launch name **Run Project Pulse Dashboard**.
- Verify launch settings use `${workspaceFolder}/app`, `python3 -m http.server 5500`, and `http://localhost:%s/index.html`.
- Start the launch configuration and confirm the browser opens `/index.html` and not the app directory listing.
- Exercise the dashboard at a desktop and narrow mobile width, checking card layout, wrapping, contrast, and badge readability.
- Confirm no console or network errors are produced beyond an intentionally invalid-data test.
- The Orchestrator should document validation completed, observed failures, and remaining limitations.

## Open questions

- What project names and sample activity values should appear in the initial data set?
- Which statuses should be treated as canonical (for example, Active, At Risk, Planning, Complete), and should status styling be restricted to a fixed set?
- What priority scale is intended (for example, High/Medium/Low or numeric ranking)?
- Should JSON loading failures use an inline visible error, a fallback card set, or both?
- Is 5500 a fixed port requirement or may the launch configuration use VS Code server port substitution if 5500 is unavailable?
- Should recent activity include a human-readable relative timestamp, or is free-form text sufficient?
- How many projects should be included in the first view for useful visual testing?
