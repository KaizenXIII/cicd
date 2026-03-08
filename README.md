# cicd

This repository contains CI/CD utilities and configuration for multiple related applications managed by a small internal team.

## Structure

- `apps/` — Each application in its own folder, with isolated dependencies.
- `shared/` — Shared scripts, templates, or configuration (if needed).
- `docs/` — Documentation for CI/CD processes and standards.
- `.github/` — GitHub Actions workflows and PR templates.

## Workflow

- All code lives in the monorepo, separated by app.
- Each app manages its own dependencies and deployment.
- Pull requests are used for code review.
- Access is open for internal contributors.

## Example Structure

```
cicd/
  apps/
    app1/
    app2/
  shared/
  docs/
  .github/
    workflows/
```

## Getting Started

1. Add your applications under `apps/`.
2. Place shared scripts or configs in `shared/`.
3. Add CI/CD workflows in `.github/workflows/`.
4. Document processes in `docs/`.
>>>>>>> 2992892 (Initial monorepo structure and docs)
