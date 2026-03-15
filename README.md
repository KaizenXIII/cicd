# cicd

A monorepo for CI/CD utilities, workflows, and configuration shared across multiple internal applications. It provides a consistent structure for teams to manage app-specific pipelines alongside reusable scripts, templates, and documentation.

## Features

- Per-application isolation under a single monorepo root
- Reusable scripts and configuration in a shared directory
- Example GitHub Actions workflow ready to copy and customize
- Centralized documentation for CI/CD processes and standards

## Repository Structure

```
cicd/
├── apps/                    # One subdirectory per application
│   └── <app-name>/          # App-specific code and dependencies
├── shared/                  # Reusable scripts, templates, and configs
├── docs/                    # Process documentation, standards, onboarding
└── .github/
    └── workflows/
        └── example.yml      # Example GitHub Actions CI workflow
```

## Prerequisites

- Git
- A GitHub account with access to the repository
- Any runtime or tooling required by the individual apps under `apps/`

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/KaizenXIII/cicd.git
   cd cicd
   ```

2. **Add a new application**

   Create a subdirectory under `apps/` for your application:

   ```bash
   mkdir -p apps/<app-name>
   ```

3. **Set up a CI/CD workflow**

   Copy the example workflow and customize it for your app:

   ```bash
   cp .github/workflows/example.yml .github/workflows/<app-name>.yml
   ```

4. **Add shared resources**

   Place any scripts, Makefile targets, or config templates that multiple apps can reuse in `shared/`.

5. **Document your process**

   Add setup instructions, workflow explanations, and best practices to `docs/`.

## CI/CD Workflow

The example GitHub Actions workflow (`.github/workflows/example.yml`) triggers on:

- Pushes to the `main` branch
- Pull requests targeting the `main` branch

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      # Add build, test, and deploy steps here
```

Extend this template with steps relevant to each application.

## Contributing

1. Fork or branch from `main`.
2. Make changes following the conventions in `docs/`.
3. Open a pull request against `main` for code review.
4. All contributors are internal team members — access is open for the team.

## License

No license file is currently present in this repository. Add one to `LICENSE` if required.
