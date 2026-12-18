---
name: stage-jira
description: Populate an operator-confirmed Jira Kanban board with Fieldnote demo issues, Collections Command Center slices, WCAG keyboard walkthrough, and contrast test from runbooks/linear-field-demos.ts. Use when staging or reconciling a Jira project for Ledgerly demos.
disable-model-invocation: true
---

# Stage Jira

Populate an existing Jira Kanban board with Ledgerly's demo issues. Assume the operator has already created the Jira project and its Kanban board.

Catalog stays Starter **$49**, Growth **$99**, Scale **$249**. Operator Avery Quinn. No real customers.

Issue bodies live in `runbooks/linear-field-demos.ts`. All fourteen issues go into the **same** Jira project:

- **Fieldnote issues** — the three in `FIELD_DEMO_ISSUES`.
- **Collections Command Center slices** — the nine in `COLLECTIONS_COMMAND_CENTER_ISSUES`, tagged with the feature note and label (§3a).
- **WCAG keyboard walkthrough** — `WCAG_KEYBOARD_WALKTHROUGH`, staged thirteenth (§3b).
- **WCAG contrast test** — `WCAG_CONTRAST_TEST`, staged fourteenth (§3c).

Do not invent another issue or a fourth price.

## 1. Atlassian MCP

Authenticate the Atlassian plugin (`mcp_auth` if tools are gated).

1. Call `getAccessibleAtlassianResources` to list accessible Atlassian servers (`url`, `name`, `id` as `cloudId`).
2. Call `atlassianUserInfo` to get the operator's `accountId`.

## 2. Confirm server and project (always prompt)

**Always prompt the operator** for both the **Atlassian server** and the **Jira project** before making any writes — never assume or guess either one, even if only one server is accessible.

1. Present the accessible Atlassian servers from `getAccessibleAtlassianResources` (site name and URL) and ask the operator to confirm:
   - Which **Atlassian server** to stage on.
   - Which **Jira project** (project key, e.g. `LY`) has the Kanban board to populate.
2. Wait for the operator's confirmation.
3. Pin the confirmed `cloudId` and project key for the rest of the run. Pass `cloudId` on every Jira MCP call.

## 3. Seed Fieldnote issues

Fetch existing issues in the project with `searchJiraIssuesUsingJql`:

```jql
project = <PROJECT_KEY> ORDER BY created ASC
```

Match each entry in `FIELD_DEMO_ISSUES` by **exact summary** (`title`) or by `previousTitles`.

- **Match found:** Call `editJiraIssue` to sync `summary`, `description`, and `priority`, then call `transitionJiraIssue` to move it to `To Do` (or the board's initial backlog/to-do status) if it is not already there.
- **No match:** Create missing issues **sequentially** in `FIELD_DEMO_ISSUES` array order (never in parallel):
  1. `Suggested credit on dsp_1043 shows $400 instead of the $249 Scale cap`
  2. `Clicking Overdue or Needs review does not filter the queue`
  3. `Invoice detail has no control to change customer email`

For each new issue, call `createJiraIssue`:

- `cloudId`: confirmed server `cloudId`
- `projectKey`: confirmed project key
- `issueTypeName`: `issue.type` (`Bug` or `Story`; fall back to `Task` if the project does not have that type)
- `summary`: `issue.title`
- `description`: `issue.description`
- `priority`: `High` (catalog `2`) or `Medium` (catalog `3`)
- `assignee_account_id`: operator's `accountId` (never create Avery Quinn as a Jira user)

Fieldnote issues carry no feature label. Do not comment as a fake reporter.

## 3a. Collections Command Center slices

Stage these **after** the three Fieldnote issues, in the **same** Jira project. Read from `COLLECTIONS_COMMAND_CENTER_ISSUES` and `COLLECTIONS_COMMAND_CENTER_LINEAR` in `runbooks/linear-field-demos.ts`.

**Tag:**
1. **Description note** — build each body with `collectionsCommandCenterDescription(issue)` so it starts with `COLLECTIONS_COMMAND_CENTER_LINEAR.note` and keeps the `Slice N of 9 · pattern · Covers …` line.
2. **Label** — apply `collections-command-center` (Jira labels cannot contain spaces).

**Reconcile:** Match by exact `summary` (`title`). Update matches in place (`editJiraIssue` + `transitionJiraIssue` to `To Do`) and create missing slices **sequentially** in array order:

1. `Customers account shows its overdue book`
2. `Recording a full payment marks the invoice paid`
3. `A payment that is not the outstanding balance does not mark the invoice paid`
4. `Account detail saves a collection note`
5. `Avery can edit a collection note for 15 minutes`
6. `Sending a Nudge logs it on the account`
7. `A Nudge that cannot be emailed shows as failed`
8. `Dashboard shows collections totals on the next load`
9. `Dollar amounts stay masked outside Starter, Growth, and Scale`

Use `issueTypeName`: `Story` (fall back to `Task`), priority `Medium`, label `collections-command-center`, and assign to the operator's `accountId`.

## 3b. WCAG audit

Stage `WCAG_KEYBOARD_WALKTHROUGH` **after** the nine Collections slices.

- `summary`: `UI changes need a WCAG 2.2 AA accessibility audit`
- `issueTypeName`: `Story` (fall back to `Task`)
- `priority`: `Medium`
- `description`: `WCAG_KEYBOARD_WALKTHROUGH.description` (starts by stating it is a manual keyboard walkthrough)
- No feature label.

Update an existing match in place and transition to `To Do`; create only if missing.

## 3c. Contrast test

Stage `WCAG_CONTRAST_TEST` **after** the keyboard walkthrough.

- `summary`: `Accessibility contrast tests fail 4.5:1 on badges, muted text, and the up KPI`
- `issueTypeName`: `Bug` (fall back to `Task`)
- `priority`: `High`
- `description`: `WCAG_CONTRAST_TEST.description`
- No feature label.

Update an existing match in place and transition to `To Do`; create only if missing.

## 3d. Extras

After seeding all fourteen issues, list any active (non-Done, non-Canceled) issues in the project whose summary is not one of the fourteen catalog titles (and was not matched via `previousTitles`).

**Confirm with the operator before closing or transitioning any extras** — the project may hold unrelated work. Never transition extras silently, and never treat the WCAG walkthrough or contrast test as extras.

## 4. Confirm

Report:

- Confirmed Atlassian server (URL and `cloudId`) and Jira project key
- Three Fieldnote issue keys + titles + URLs (confirming the filter issue is second in its create batch)
- Nine Collections Command Center issue keys + titles + URLs (with `collections-command-center` label and feature note)
- WCAG keyboard-walkthrough issue key + title + URL
- Contrast-test issue key + title + URL
- Any active extra issues left untouched or transitioned with confirmation

## Never

- Never assume the Atlassian server or Jira project — always prompt and wait for confirmation.
- Never create a new Jira project or Kanban board; assume the operator already created it.
- Never put the Collections Command Center slices in a second project.
- Never complete dispute resolution, migrate suggested-credit, or edit `tests/suggested-credit-api.test.ts` or the seed.
