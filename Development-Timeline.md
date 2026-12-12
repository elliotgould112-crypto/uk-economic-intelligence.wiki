# Development Timeline

## 12 December 2026

### Stage 1 — Project setup

**Status:** Completed

**Application commit:** `2c37195`

Completed activities:

- Configured Python 3.12 alongside an existing Python 3.14 installation.
- Installed and authenticated GitHub CLI.
- Configured VS Code and its command-line integration.
- Created and cloned the public GitHub repository.
- Established the application directory structure.
- Created an isolated Python virtual environment.
- Installed project dependencies and recorded exact versions.
- Configured environment variables and Git exclusions.
- Created a Databricks Free Edition workspace.
- Established OAuth authentication through the Databricks CLI.
- Verified Databricks Python SDK connectivity.
- Successfully executed a SQL statement against a remote Databricks SQL warehouse.
- Committed and pushed the initial development environment.

**Validation:** SQL execution returned `SUCCEEDED` and the expected result of `1`. The local Git branch was synchronised with the remote repository.

### Stage 2 — Data discovery and requirements

**Status:** In progress

- Identified candidate UK economic datasets.
- Proposed geographical and historical scope.
- Defined preliminary analytical questions.
- Proposed initial business metric definitions.
- Designed a preliminary dimensional data model.
- Established the project engineering Wiki.

**Outstanding:** Physical source inspection, schema validation, data dictionary and formal requirements documentation.