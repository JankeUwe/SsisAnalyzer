# SSIS Analyzer — User Manual

SSIS Analyzer loads SQL Server Integration Services projects, shows **every** element of
each package, visualizes the control flow, lets you compare two versions, traces data
**lineage**, and exports self‑contained HTML documentation. Windows desktop app (.NET
Framework 4.8, WinForms), Visual‑Studio dark theme.

---

## 1. Getting started

1. Launch **SsisAnalyzer.exe**. The window opens centered with an empty **Workspace**. Add
   one or more sources (§2).
2. Loaded sources are remembered and reloaded on the next start.

Layout: left a **tree** of everything, top‑right a **control‑flow diagram**, bottom‑right a
**details** pane. A search box sits above the tree; the toolbar mirrors the **File** menu.

---

## 2. Loading projects (sources)

Toolbar / **File** menu:

| Action | What it does |
|--------|--------------|
| **Add** | Add one or more `.ispac` project files. |
| **DTSX** | Add a single standalone `.dtsx` package (loaded as a one‑package project). |
| **SSISDB** | Load a deployed project from the SSIS catalog (see below). |
| **Remove** | Remove the selected project from the workspace. |
| **Refresh** | Reload all sources from disk / catalog. |

Each project is labeled in the tree with its origin, e.g. `ZEBRA ⟨Zebra.ispac⟩` or
`ZEBRA ⟨SSISDB SRV/Folder⟩`, so identically named projects stay distinguishable.

### Loading from SSISDB
**File → Load from SSISDB…** → enter the **Server**, choose **Windows** or **SQL** auth
(user/password), click **Connect**, pick a folder/project, then **Load**. The project binary
is fetched via `catalog.get_project` and analyzed exactly like a file. Catalog‑only metadata
(deployment info, environments + variables, configured parameter values, references) appears
under the project's **Catalog** branch. *Passwords are never stored*; SQL‑auth sources prompt
again on reload.

---

## 3. Exploring a package

Expand a project → **Packages** → a package. Each package exposes:

- **Properties** (creator, dates, protection level, locale …)
- **Parameters**, **Variables**, **Connections** (connection string broken into server/db/user)
- **Expressions** — all SSIS expressions in the package (variable, connection‑string and
  precedence‑constraint expressions) collected in one place
- **Control Flow** — the executable/container tree in **execution order** (topologically
  sorted by precedence constraints), nested containers included
- **Event Handlers**
- Data‑flow tasks list their **components** with input/output columns

Select any node to see its details (bottom‑right) and, for tasks, the surrounding package in
the diagram (top‑right). **Execute SQL** tasks show the connection, parameter/result bindings
and the SQL; **Data Flow** components show source/target tables and columns. SQL is
**auto‑formatted and syntax‑highlighted**.

### Control‑flow diagram
The top‑right panel draws the package/container as boxes (positioned from the package's saved
layout) with precedence arrows. Click a box to select the matching tree node.

### Search
Type in the **Search** box above the tree (≥ 2 chars): matches are highlighted and expanded,
the count shows in the status bar, **Enter** jumps to the next match.

---

## 4. Compare two projects

**File → Compare projects…** — pick **A (old)** and **B (new)** from the loaded projects
(any mix of file / SSISDB). Use this e.g. **before a deploy**: load the `.ispac` build and the
deployed SSISDB project, then compare.

The compare window shows a color‑coded tree (＋ added / − removed / ~ changed); real changes
are **bold**, containers show a difference count even when collapsed. SQL changes show a
line‑by‑line diff. Toggles: **Differences only** and **Hide deployment‑only** (suppresses
inherent file↔catalog noise such as `ProtectionLevel`). **Export as HTML…** writes the report.

---

## 5. Data lineage

**File → Lineage** (or toolbar) builds lineage across the **whole workspace** (cross‑project,
end‑to‑end). Tabs:

- **Table flow** — source‑table → target‑table edges, with the package/task that creates them.
- **Table explorer** — pick a table to see its **upstream** sources and **downstream** targets
  (transitive), plus **Affected packages** (impact analysis: everything that touches this
  table or anything downstream of it). Double‑click a table to recenter on it.
- **Package call graph** — which package executes which (from Execute Package Tasks).
- **Column links** — source‑column → target‑column mappings *within each data flow*.

> Scope note: column‑level lineage is reliable **within a data flow** (from `lineageId`).
> Table‑level lineage from Execute SQL Tasks is heuristic (parsed from the SQL text).

**Export as HTML…** produces a lineage report including a drawn **package‑flow SVG graph**.

---

## 6. HTML export

**File → Export HTML…** → choose a folder. Produces a self‑contained set:

- `index.html` — overview of all projects + link to the workspace lineage report
- one page per project — every element as tables/forms, formatted & highlighted SQL,
  an embedded control‑flow SVG per package, and an **Expressions** table
- `lineage.html` — the workspace‑wide lineage report

No external dependencies; open `index.html` in any browser.

---

## 7. Named workspaces

- **File → Save workspace as…** — save the current set of sources to a `.ssisws` file.
- **File → Open workspace…** — load a saved `.ssisws` set.

Useful for keeping separate sets (e.g. *DEV*, *PROD*, *handover*). The current workspace is
also auto‑persisted between sessions.

---

## 8. Appearance

Visual‑Studio dark theme throughout (dark title bar, menus, toolbar, tree, lists, tabs,
diagram), monochrome toolbar icons.

---

## 9. Command line (automation / CI)

```
SsisAnalyzer.exe --dump    <project.ispac>                  Console summary of the parse
SsisAnalyzer.exe --export  <project.ispac> [outDir]         Write the HTML documentation
SsisAnalyzer.exe --compare <a.ispac> <b.ispac> [out.html]   Write a comparison report
SsisAnalyzer.exe --lineage <project.ispac>                  Lineage summary + lineage.html
```

---

© dtcSoftware · https://www.powershelldba.de
