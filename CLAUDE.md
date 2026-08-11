# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current State

This repository is a **scaffold only**: every file under `timetable_optimizer/` (including `requirements.txt`, `main.py`, and all tests) is currently empty (0 bytes). There is no implemented code, no dependencies pinned, and no build/lint/test tooling configured yet. Verify a file actually has content before assuming behavior from its name.

There are no working commands to document yet. When implementing begins, populate `timetable_optimizer/requirements.txt` and update this section with the real run/test commands.

## Intended Architecture

The directory layout defines the planned shape of a school/course **timetable optimization application** with a UI, organized into four layers under `timetable_optimizer/`:

- **`models/`** — domain layer: `data_models.py` (core entities), `timetable.py` (the timetable representation being optimized), `constraints.py` (hard/soft constraint definitions).
- **`algorithms/`** — solver layer with a strategy pattern: `base_solver.py` is the common solver interface, with three interchangeable implementations planned — `genetic_solver.py` (genetic algorithm), `sa_solver.py` (simulated annealing), and `cp_solver.py` (constraint programming).
- **`ui/`** — presentation layer: `main_window.py` as the entry window, with `input_forms.py`, `output_views.py`, and reusable `widgets.py`.
- **`utils/`** — supporting services: `data_loader.py` (input ingestion), `validator.py` (data/constraint validation), `exporter.py` (result export), `visualizer.py` (timetable rendering).

`main.py` is the application entry point and `config.py` holds configuration. Tests live in `timetable_optimizer/tests/`, split by layer (`test_models.py`, `test_algorithms.py`).

When implementing, keep new solver algorithms behind the `base_solver.py` interface so the UI and tests can treat solvers interchangeably, and keep constraint logic in `models/constraints.py` rather than inside individual solvers.
