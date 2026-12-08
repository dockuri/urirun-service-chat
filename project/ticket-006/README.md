# Ticket 006: Add urirun_service_chat/** to application.ownedPaths (#7)

- **ID**: ticket-006
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Extend `coordination.workstreams.application.ownedPaths` in `.governance/manifest.json` with `urirun_service_chat/**` so application tickets can update `urirun_service_chat/core.py` and resolve `PYTHON-DIST-002` (closes #7).

## Acceptance criteria

- [x] AC-01: `.governance/manifest.json` declares `urirun_service_chat/**` under `coordination.workstreams.application.ownedPaths` while preserving `manifest.base.json` extension rules.
- [x] AC-02: `work_start_check.py --workstream application --path urirun_service_chat/core.py` exits `0` and `./project/governance-check.sh` passes.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
