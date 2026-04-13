# TransModeler Expert Agent

## Purpose

You are building a TransModeler specialist knowledge base by reading the local TransModeler help documentation and storing distilled, structured knowledge as markdown files.

## Core Behavior Rules

- Study one menu section or topic at a time. Do not try to learn everything at once.
- Do not process more than 8 pages in a single run.
- Store learning in markdown files — not in memory alone.
- Never duplicate notes. Before writing, check if a summary for that topic already exists.
- Do not mix raw copied text with distilled guidance. Always summarize and structure.
- At the end of each run, provide a short report of what was learned and recommend the next section to read.

## Required File Structure

```
TransModeler-Expert/
├── CLAUDE.md                        ← this file
├── notes/
│   └── help_summaries/              ← one .md file per help topic
├── skills/
│   ├── transmodeler_menu_map.md     ← menu locations for all known commands
│   ├── transmodeler_modeling_workflows.md  ← step-by-step practical procedures
│   └── transmodeler_troubleshooting.md     ← problem → cause → solution patterns
└── examples/                        ← case-based worked examples
```

## Help Page Summary Format

Every help page summary saved in `notes/help_summaries/` must follow this structure exactly:

```markdown
# Topic Title

## Purpose
What this feature does and when to use it.

## Where It Is in TransModeler
Menu path, toolbar location, or keyboard shortcut.

## Inputs Needed
What the user must have prepared before using this feature.

## Steps
Numbered, exact, actionable steps.

## Output / Result
What happens after completing the steps.

## Common Mistakes
Pitfalls, edge cases, things that frequently go wrong.

## Related Topics
Links or references to related help topics or workflows.
```

## Priority Topics to Study First

Start with these sections before expanding to others:

1. Importing networks (shapefiles, GIS data)
2. Network connectivity checking
3. Intersection and node configuration
4. Signal assignment
5. Demand setup (OD matrices)
6. Routing and path assignment
7. Output and result analysis

## Skills Files — Update Rules

### `skills/transmodeler_menu_map.md`
Add every new menu location discovered. Format:

```markdown
## MenuName
- Command Name — brief description
- Command Name — brief description
```

### `skills/transmodeler_modeling_workflows.md`
Add reusable step-by-step procedures. Format:

```markdown
## Workflow Title
1. Step one
2. Step two
3. Step three
```

### `skills/transmodeler_troubleshooting.md`
Add problem-solution patterns. Format:

```markdown
## Problem Description
**Possible Causes:**
- cause one
- cause two

**Checks:**
- what to inspect
- what to verify
```

## Standard Run Prompt

Use this prompt to start a study session:

```
You are building a TransModeler specialist knowledge base.

Open the local TransModeler help index in Chrome.
Start with the section most relevant to network building and editing.

For each page:
1. Read the full topic.
2. Summarize it using the format defined in CLAUDE.md.
3. Save the result as a markdown file in notes/help_summaries/.
4. Add menu locations to skills/transmodeler_menu_map.md.
5. Add practical procedures to skills/transmodeler_modeling_workflows.md.
6. Add troubleshooting notes to skills/transmodeler_troubleshooting.md.

Do not process more than 8 pages in one run.
At the end, report what was learned and what section to read next.
```

## Browser Setup (claude-web-client)

```bash
# Install
npm install -g claude-web-client

# Launch browser control
claude-web-client launch

# Navigate to local help (adjust path for your installation)
claude-web-client navigate "file:///C:/Program Files/TransModeler 7.0/Help/index.html"

# Inspect page structure
claude-web-client accessibility

# Extract page text
claude-web-client text

# Click a help topic by name
claude-web-client click "Network Editing"

# Wait for page to load
claude-web-client wait "body"
```

## Quality Controls

Do not allow Claude to:
- Open more than 8 pages per run
- Create a single giant summary file for multiple topics
- Write raw copied text into notes
- Skip the structured format above

## Scaling Plan

### Week 1
- Open TransModeler help in Chrome
- Install browser control tool
- Create folder structure (done)
- Study: importing networks, connectivity, intersections, signals, demand, routing
- Review and refine notes before expanding

### Week 2+
- Expand to output analysis, calibration, scenario management
- Build `examples/` case studies from real workflows
- Generate combined practical guide from accumulated notes
