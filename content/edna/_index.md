---
title: "EDNA – Engineering provenance for engineers and AI agents"
description: "EDNA 1.5 helps agents discover MCP tools, recover design decisions and verify calculations. Trace simulation inputs and coordinate agents through a local CLI, Python API and MCP server."
---

![EDNA Whiteboard Diagram](/media/edna_whiteboard_image.png)

## EDNA 1.5 — Agent discovery

Start a read-only MCP session and call `edna_discover` with `{}`. Choose a project from `data.workspace.projects`. The response groups the tools available to this session by engineering question. All 41 read-only tools include example inputs.

| Question | MCP tools |
| --- | --- |
| What did the last worker leave me? | `edna_brief`, `edna_handover`, `edna_task_list` |
| Which run did we select? | `edna_decisions`, `edna_run_show` |
| Does the evidence still hold? | `edna_verify`, `edna_validation_list`, `edna_validation_replay` |

For 1.5, [install from the repository](https://github.com/JamiA97/edna#install-from-this-repository) and [configure your MCP host](https://github.com/JamiA97/edna/blob/master/docs/MCP.md). Check the version returned by discovery when using [Glama](https://glama.ai/mcp/servers/JamiA97/edna) or a package registry. Those releases update separately.

### Engineering validation

EDNA tracks the files, calculations and decisions behind an engineering result. EDNA lets engineers and AI agents check whether a completed run meets its requirements. It converts units, checks limits and tolerances, compares results with a baseline and verifies the input and output files used by the run.

[PyPI package](https://pypi.org/project/eng-dna/) · [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0/servers/io.github.JamiA97%2Fedna/versions/latest) · [GitHub repository](https://github.com/JamiA97/edna)

### Install and check units

Use Python 3.10 or later in a virtual environment. The MCP extra includes the local agent server. Existing 1.3 studies need no migration.

```bash
python -m pip install --upgrade 'eng-dna[mcp]>=1.4.0'
edna --version
edna units convert --value 210 --unit kPa --to bar --json
```

The conversion returns 2.1 bar and works without a study database.

### Validate a run

In an existing study, replace `RUN_ID` with a run that recorded efficiency. This example requires captured inputs and outputs and an efficiency between 82% and 100%. Choose limits from your own requirements.

```bash
RULES='{"require_inputs":true,"require_outputs":true,"checks":[{"metric":"efficiency","unit":"%","min":82,"max":100}]}'
edna validate --run RUN_ID --rules "$RULES" --json
edna validation record --run RUN_ID --rules "$RULES" --json
```

A recorded fraction of 0.84 converts to 84%. Check `data.passed` for the overall result and `data.results` for individual findings. The second command saves the evidence for review. Use `edna validation replay REPORT_ID` to repeat the checks after files change. [Read the validation guide](https://github.com/JamiA97/edna/blob/master/USAGE.md#engineering-validation-in-14).

### Engineering memory and agent coordination

Workers sharing a local study can read a project briefing, look up failed attempts and inspect the work queue. Replace `PROJECT_ID` with an ID from discovery.

```bash
edna discover --json
edna brief --project PROJECT_ID --budget 2000 --json
edna failures --project PROJECT_ID --json
edna swarm status --project PROJECT_ID --json
edna task list --project PROJECT_ID --status-filter ready --json
```

Use a distinct session for each worker. Contributors can claim tasks, reserve files and calculations, renew leases and hand work to another agent. [Try the five-worker study](https://github.com/JamiA97/edna/blob/master/docs/SWARM_GUIDE.md).

### Connect an agent

In the study directory, preview the local integration before installing it.

```bash
edna discover --json
edna agent install --dry-run
edna agent install
```

For a new directory, `edna agent init` creates the database and installs the integrations. Five skills cover discovery, onboarding, impact analysis, execution records and handovers. The generated MCP server starts read-only. Agents can call `edna_discover` to find available operations and projects.

[Installation guide](https://github.com/JamiA97/edna/blob/master/docs/DISCOVERY.md) · [Five-worker study](https://github.com/JamiA97/edna/blob/master/docs/SWARM_GUIDE.md) · [Agent index](/edna/llms.txt) · [MCP manifest](https://github.com/JamiA97/edna/blob/master/server.json)

## Contents

{{< toc >}}

## Why EDNA?

When a mesh changes, EDNA can show which simulations used the earlier file and which reports depend on those results. The CLI, Python client and MCP server read the same local SQLite database. You can exchange lineage through JSON bundles.

## How EDNA works (high level)

- **DNA tokens:** Immutable IDs assigned per artefact; moving or renaming files does not change the DNA.  
- **SQLite lineage store:** `eng_dna.db` holds artefacts, edges, tags, notes, events, and projects.  
- **Sidecars** store the DNA token, hash, type and path beside each tracked file. The engineering file stays unchanged.
- **Lineage graph:** Nodes are artefacts; edges capture relations like `derived_from`, `uses`, `validated_by`, and `supersedes`.  
- **Events:** `created`, `derived`, `moved`, `versioned`, `sidecar_restored`, etc., log the story over time.

## Core workflows

**Initialise a workspace and project**

```bash
edna init
edna project add demo --name "Demo Build"
edna project add aero --name "Wing Study"
```

**Tag files with context**

```bash
edna tag cad/wing.sldprt --type cad --project aero --tag baseline --description "Initial loft"
edna tag reports/loads.md --type report --tag review --project aero
edna tag scripts/cleanup.py --type script --tag util
```

**Link derived artefacts**

```bash
edna link results/run1_pressures.csv \
  --from cfd/run1.jou \
  --relation derived_from \
  --reason "post-processing"
```

**Trace lineage**

```bash
edna trace results/run1_pressures.csv
```

**Visualise the graph**

```bash
edna graph cad/wing.sldprt --scope full --direction LR > lineage.mmd
```

**Export/import portable lineage**

```bash
edna export --project demo --output edna_lineage_demo.json
edna import edna_lineage_demo.json --dry-run
edna import edna_lineage_demo.json
```

**Repair and rescan**

```bash
edna rescan ./workspace
```

## Detailed CLI usage

### Search across tags, types, and projects

```bash
edna search --tag baseline --project aero
edna search --type cad
```

### Correct mistaken lineage

```bash
# Remove an incorrect derived_from edge but keep an audit trail
edna unlink results/run1_pressures.csv \
  --from cfd/run1.jou \
  --relation derived_from

# Preview unlinking without DB changes
edna unlink results/run1_pressures.csv \
  --from cfd/run1.jou \
  --relation derived_from \
  --dry-run
```

### Day in the life – designer iterating a geometry

```bash
edna init
edna project add aero --name "Wing Study"
edna tag cad/wing.sldprt --type cad --tag v1 --project aero
edna tag cfd/mesh.jou --type cfd --project aero --tag v1
edna link cfd/mesh.jou --from cad/wing.sldprt --relation derived_from --reason "meshing"

# Designer tweaks geometry (new version auto-linked)
edna tag cad/wing.sldprt --type cad --tag v2
edna tag cfd/mesh.jou --type cfd --tag v2 --force-overwrite
edna link cfd/mesh.jou --from cad/wing.sldprt --relation derived_from --reason "meshing update"

edna graph cad/wing.sldprt --scope full --direction LR > lineage.mmd
```

### Checking file integrity

```bash
edna verify reports/day1.md --json
edna impact reports/day1.md --json
```

Review downstream impact before editing. Use the default snapshot mode for a new version or `edna tag reports/day1.md --mode wip` for a work-in-progress save that keeps its identity.

### Lineage diagram (conceptual)

```
Projects: [aero]

edna_parent1 ---- derived_from ----> edna_childA
     |                                   |
     | linked (relation=notes)           | derived_from
     v                                   v
  events (created, moved, versioned)  edna_childB
```

### Export, trace, and graph

```bash
edna trace results/new.csv
edna graph results/new.csv > lineage.mmd
edna graph results/new.csv --format dot --scope full --direction LR > lineage.dot

edna export --project demo --output edna_lineage_demo.json
edna import edna_lineage_demo.json --dry-run
edna import edna_lineage_demo.json
```

### Project management

```bash
edna project add demo --name "Demo Build"
edna project list
edna project show demo
edna project files demo
edna project delete demo --dry-run
edna project delete demo --force
edna project delete demo --purge-sidecars --dry-run
edna project delete demo --purge-sidecars --force
```

### Rescanning and repair

```bash
edna rescan ./workspace
```

### FAQ

- **When does a DNA token change?** A new snapshot gets its own identity and a link to its parent. Work-in-progress saves retain the existing identity.
- **Can agents approve a result automatically?** Recording a validation report leaves a proposed note. Keep approval as a separate review decision.
- **What moves with a lineage bundle?** Engineering records can travel with a project. Task assignments, leases and local audit history stay in the study database.

## Learn more

- Source: [edna on GitHub](https://github.com/JamiA97/edna)  
- Design notes: [`Background.md`](https://github.com/JamiA97/edna/blob/master/Background.md) and [`USAGE.md`](https://github.com/JamiA97/edna/blob/master/USAGE.md)

[Back to top](#contents)
