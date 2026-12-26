# Task Allocation Tracker – NABL PMO workspace

A single-page project-management workspace for NABL digital projects. It needs no build step or server: it's one `index.html` file.

## Pages (left sidebar)

| Group | Page | What it does |
|---|---|---|
| Plan | Overview | Key figures, completion by bucket, task status mix, team workload, overdue and due-this-week tasks, commercial snapshot, watchlist |
| Plan | Today | Daily to-do list. Finished items can be logged into the task register in one click (**Log to task list**); open register tasks can be pulled into today's list |
| Delivery | Portfolio | Portfolio view grouped by bucket: health (RAG) summary, table view with expandable task and subtask rows (health, status, priority, owner, progress, open/overdue tasks, next deadline, timeline, contract value, last update) and board view with drag-and-drop between buckets. Each project opens in a side panel for editing; buckets are managed in one panel |
| Delivery | Tasks | Task register with subtasks (add with “+ Sub”, progress rolls up to the parent, parent closes when all subtasks are done): assignee, priority, colour-coded status, start, due, revised due, % complete, pending from, blocker, next action; filters, grouping and sorting |
| Delivery | Gantt timeline | Project-wise Gantt chart (weeks / months / quarters) with today line, progress shading, overdue outlines and milestones. Dates are editable in the grid |
| Commercials | Work orders | WO/PO register: value with GST, validity, invoiced, paid, balance and % utilised |
| Commercials | Invoices | Vendor invoices linked to WOs, status flow from Received to Paid, payment due dates, UTR, ageing (0–30 / 31–60 / 61–90 / 90+ days) |
| Admin | Team | Team & productivity: capacity and load per person (Available / Balanced / Overloaded), open, overdue, blocked and stale work, completions in 30 days, on-time rate, cycle time, weekly throughput, a member detail panel, and an assignment helper that suggests the least-loaded person |
| Admin | Settings & data | Edit dropdown lists, copy CSV for Excel, download / restore JSON backups |

## Where data is saved

- Every change is saved automatically in **your browser** (localStorage).
- Data is **not shared** between browsers, computers or people. Each person who opens the site sees the starting data until they import a backup.
- Clearing browser data deletes your changes, so use **Settings & data → Download backup (.json)** regularly.
- To move your data to another computer, download a backup and use **Restore from file** there.
- The starting data is embedded in `index.html`. This repository is public, so anyone can read that data.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Deploy on Vercel

1. Sign in at https://vercel.com with your GitHub account.
2. Click **Add New… → Project**.
3. Under **Import Git Repository**, find `Task-Allocation-Tracker` and click **Import**. If it isn't listed, click **Adjust GitHub App Permissions** and give Vercel access to this repository.
4. On the configuration screen:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** leave empty (or turn on Override and leave it blank)
   - **Output Directory:** leave empty (`.` / default)
   - **Install Command:** leave empty
5. Click **Deploy**. After about a minute you get a URL such as `https://task-allocation-tracker.vercel.app`.
6. Every push to `main` redeploys automatically.

### Updating the starting data

1. Download a backup from **Settings & data → Download backup (.json)** (or copy the JSON backup).
2. Replace the JSON inside `<script type="application/json" id="data"> … </script>` in `index.html` with it. Write every `<` as `\u003c`.
3. Commit and push. Vercel redeploys.

People who already have changes saved in their browser keep their own copy until they restore a backup.
