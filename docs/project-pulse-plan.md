# Mona's Project Pulse Dashboard Implementation Plan

## Goal

Create a lightweight, polished static dashboard that helps contributors scan project names, owners, statuses, recent activity, and priority. The dashboard should be viewable through VS Code at `http://localhost:5500/index.html`.

## File assignments

| File | Primary owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder, guided by Designer | Build the semantic page shell, reference the stylesheet and JSON data, fetch and render project cards, and provide loading, empty, and fetch-error states. Each rendered card must use the `project-card` class and show each project's name, owner, status, recent activity, and priority. |
| `app/styles.css` | Designer, implemented by Coder | Define the `.dashboard` layout and `.project-card` styles. Create status badges, accessible priority treatments, readable typography and spacing, visible focus styles, and a responsive layout. Do not rely on color alone to convey status or priority. |
| `app/project-data.json` | Coder | Define a top-level `projects` array. Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`. Include representative project states and keep the JSON valid and consistent. |
| `.vscode/launch.json` | Coder | Add strict JSON configuration named `Run Project Pulse Dashboard`, run `python3 -m http.server 5500` from `${workspaceFolder}/app`, and open `http://localhost:%s/index.html`. |

## Responsibilities

**Designer**

- Set the dashboard's visual hierarchy, card layout, status and priority treatment, and responsive behavior.
- Ensure the first view clearly reads as a Project Pulse dashboard.
- Prioritize accessibility, contrast, readable spacing, and visible keyboard focus.
- Communicate design decisions and validation recommendations to the Coder and Orchestrator.

**Coder**

- Implement the agreed HTML structure, JSON data contract, and framework-free data rendering.
- Apply the Designer's direction in the assigned stylesheet.
- Handle loading, empty, invalid-data, and fetch-error states explicitly.
- Create the VS Code launch configuration and report implementation and validation results.

## Dependencies and sequence

1. Agree on the JSON property names and representative status/priority values.
2. The Coder creates `app/project-data.json`; the Coder can establish the page structure and fetch logic once this contract is set.
3. The Designer defines the layout and visual treatment; the Coder applies it in `app/styles.css` using stable hooks in the HTML.
4. The Coder creates `.vscode/launch.json` with the app directory as the server root. This can happen alongside the app implementation once the serving assumption is confirmed.
5. After all four files are integrated, validate the data, launch configuration, rendered dashboard, and responsive layout together.

## Parallel work decisions

- The Designer can work on visual direction while the Coder creates the sample JSON, since the visual direction and data content are independent.
- The Coder can create the launch configuration alongside app markup after confirming that `app/` is the HTTP server root.
- HTML rendering and CSS integration can proceed concurrently after agreeing on the project data contract and CSS hooks, with the Coder responsible for final integration.
- JSON shape must be decided before finalizing data-driven rendering. End-to-end browser validation must wait until HTML, CSS, JSON, and launch configuration are all present.

## Edge cases and assumptions

- Serve the app over HTTP; opening `index.html` directly may prevent `fetch()` from loading the JSON.
- Show a useful empty state if `projects` is empty, and a visible error if the request fails or the JSON is invalid.
- Render a variable number of projects rather than relying on a fixed card count.
- Keep status and priority understandable without color alone.
- This is a static dashboard; filtering, sorting, persistence, and live API integration are out of scope.

## Validation expectations

- Run `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
- Confirm the page title is `Project Pulse` and that the page references `styles.css` and `project-data.json`.
- Confirm each rendered `.project-card` displays name, owner, status, recent activity, and priority; check loading, empty, and error states.
- Confirm `.dashboard`, `.project-card`, `border-radius`, and `box-shadow` are defined in `app/styles.css`.
- Confirm the launch configuration uses the expected name, command, working directory, and URL.
- Launch the dashboard and verify the UI opens rather than a directory listing. Check desktop and narrow-screen layouts for readability and horizontal overflow.
