<!-- organization-workspace:begin -->
# inventory - working contract

One job: Own device catalogs, locations, stock movements and purchase requests; read recorder IDs/names from Staff.

## Inputs
- Working/reference: `AGENTS.md`.
- Working/reference: `README.md`.
- Working/reference: `data/details.csv`.
- Working/reference: `data/locations.csv`.
- Working/reference: `scripts/inventory.py`.
- Working/reference: `scripts/github_inventory.py`.
- Working/reference: `scripts/staff.py`.

Load the selected task inputs, not the entire repository.

## Process
1. Inspect the task and existing diff; identify the source owner.
2. Edit the authoritative source, then generate only the affected outputs.
3. Run applicable checks and record actual results and source revisions.
4. Hand off affected consumers; distinguish local changes, publication, and any applicable approval.

### Configured commands
- From this repository root: `python -m unittest discover -s tests -v`.
- From this repository root: `python -m scripts.inventory`.

Commands are documented, never executed by the workspace generator.

## Outputs
- `data/requests`.
- `data/movements.csv`.
- `data/purchase_requests.csv`.

## Check
Run python -m unittest discover -s tests -v with mocked GitHub. For source-data work run python -m scripts.inventory; documented ambiguous/missing sources may return 1 and must remain unresolved without evidence. Do not invent counts, merge items or submit test movements.

An automated check writes a task-local `check.md` inside `tmp/` or beside its deliverable beginning with `pass` or `fail: <reason>`; a failure stops the next handoff.

## Consumes from
- [staff](../staff/CONTEXT.md).

Root files follow the [shared convention](../workspace/ROOT_FILES.md).
<!-- organization-workspace:end -->
