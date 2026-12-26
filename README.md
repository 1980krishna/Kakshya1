# Kakshya — Orbital Intelligence frontend

This is the working frontend repository for maintenance and validation of the existing orbital intelligence application. The earlier snapshot in [Kakshya](https://github.com/1980krishna/Kakshya) is retained unchanged. The separate [backend repository](https://github.com/1980krishna/kakshya-backend) is maintained independently.

## Recovered baseline

- Main commit: `2b81c5fc4d1fab7bf15de13e7712b87d72c6f40b`
- `index.html`: entry page.
- `kakshya-dashboard.html`: dashboard, embedded HTML/CSS/JavaScript, Three.js and Satellite.js.
- `kakshya-disclaimer.html`: disclaimer page.

## Target structure (proposed, not yet migrated)

```text
assets/
src/
  components/
  orbit/
  data/
  ui/
tests/
docs/
index.html
kakshya-dashboard.html
kakshya-disclaimer.html
```

Extract modules incrementally, preserving URLs, behaviour and dependencies. Before moving files, establish a reproducible baseline and smoke tests covering dashboard load, 3D display, satellite tracking, pass prediction, conjunction screening, eclipse predictions, exports and external data failures.

## Development workflow

- `main`: existing baseline; no direct changes during development.
- `develop`: integration and validation branch.
- `feature/<name>` and `fix/<name>`: short-lived branches based on `develop`.
- Open reviewable pull requests; merge to `main` only after approval and regression checks.
- Record a known-good commit and rollback path before each release.
- Do not commit credentials, environment secrets, customer data, or confidential research.
- Confirm the actual deployment branch and environment in the hosting service before release; this document does not change deployment settings.

These are working conventions, not enforced GitHub branch protection settings.
