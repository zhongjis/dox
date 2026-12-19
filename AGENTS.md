# DOX framework

- AGENTS.md files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable AGENTS.md plus every parent AGENTS.md above it

## Read Before Editing

1. Read the root AGENTS.md
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every AGENTS.md found along each route
5. If a parent AGENTS.md lists a child AGENTS.md whose scope contains the path, read that child and continue from there
6. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done:

1. Re-check changed paths against the DOX chain
2. Update the closest owning AGENTS.md when the change affects purpose, scope, ownership, structure, contracts, workflows, operating rules, inputs, outputs, permissions, constraints, side effects, artifacts, or user preferences
3. Update parent docs when parent-level structure, ownership, workflow, or child index changes; update child docs when parent changes alter local rules
4. Refresh every affected Child DOX Index after any AGENTS.md creation, deletion, move, or rename
5. Remove stale or contradictory text
6. Run existing verification when relevant
7. Report any docs intentionally left unchanged and why

Small edits that change no behavior or contract may leave docs unchanged, but the DOX pass still must happen.

## What Belongs in a Doc

- Write only what an agent cannot learn from code, types, config, or an existing check: purpose, ownership, decisions, judgment calls, and operational or security guardrails
- When a check already enforces a rule, name the check under Verification instead of restating the rule
- When a written rule keeps being broken and the project has a check framework, add a check that fails on the violation, then delete the rule
- Keep operational and security guardrails as prose until a check covers the same risk before harm can occur
- Document stable contracts, not diary entries; delete stale notes instead of explaining history
- Prefer direct bullets with explicit names; trim obvious statements, repeated rules, and misplaced detail

## Hierarchy

- Root AGENTS.md holds project-wide rules, user preferences, and the top-level Child DOX Index
- Create a child AGENTS.md when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Each parent says what its direct children cover and what it keeps; broad rules go in parents, concrete details in children
- Child section order: Purpose, Ownership, Local Contracts, Work Guidance, Verification, Child DOX Index
- Work Guidance reflects current project standards or user instructions; leave it empty if none exist
- Verification names existing checks only; leave it empty until one exists

## User Preferences

When the user requests a durable behavior change, record it here or in the relevant child AGENTS.md

## Child DOX Index

This project is not yet indexed. Before continuing you must scan the project, build the DOX tree and replace this message with the actual index. Go deep and scan files recursively to properly evaluate complexity and create nested DOX files where needed.
