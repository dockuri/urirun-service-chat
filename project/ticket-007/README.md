# Ticket 007: Expose --version flag in urirun-service-chat CLI (#9)

- **ID**: ticket-007
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Expose `-V` / `--version` CLI version introspection on `urirun-service-chat` / `urirun-chat` (`urirun_service_chat/core.py`) using package metadata / `VERSION` and cover it with unit tests (`tests/test_cli_version.py`) to resolve `PYTHON-DIST-002` (closes #9).

## Acceptance criteria

- [x] AC-01: `urirun-service-chat --version` and `-V` print `urirun-service-chat <version>` and exit `0`.
- [x] AC-02: `tests/test_cli_version.py` and the full repository test suite pass; `PYTHON-DIST-002` is cleared and `./project/governance-check.sh` passes.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
