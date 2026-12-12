# Stage 01 — Project Setup

**Date:** 12 December 2026

**Status:** Completed

## 1. Objective

Establish a reproducible, secure and version-controlled development environment for an end-to-end data engineering and AI analytics platform.

## 2. Development environment

- macOS on ARM64
- Python 3.12.16
- Git 2.39.5
- Visual Studio Code
- Homebrew
- GitHub CLI
- Databricks CLI

## 3. Engineering decisions

### ED-001 — Python version

Python 3.12 was selected instead of the existing Python 3.14 installation to reduce potential compatibility risks with data engineering libraries.

Both Python versions can coexist without interfering with each other.

### ED-002 — Virtual environments

A project-specific virtual environment was created using:

`python3.12 -m venv .venv`

Virtual environments isolate dependencies, prevent conflicts between projects and provide greater control over the execution environment.

### ED-003 — Dependency management

Two dependency files were introduced:

- `requirements.txt`: Direct project dependencies.
- `requirements.lock.txt`: Exact installed dependency versions, including transitive dependencies.

The lock file improves reproducibility, although platform-specific dependency differences may require additional management later.

Dependency consistency was verified using `python -m pip check`.

### ED-004 — Cloud data platform

Databricks Free Edition was selected to develop practical experience with a cloud-based data platform without incurring initial infrastructure costs.

The planned architecture uses Delta Lake, PySpark, SQL warehouses and dbt.

Free Edition resource limitations may affect future orchestration and deployment decisions.

### ED-005 — Credential management

Sensitive configuration is stored locally rather than hardcoded into application code.

- `.env` contains local configuration.
- `.env.example` documents required variables without containing credentials.
- `.gitignore` excludes local secrets and virtual environments.

Databricks authentication uses OAuth through a named CLI profile rather than a hardcoded personal access token.

### ED-006 — Repository structure

Application code, ingestion logic, notebooks, dbt models, tests, documentation and front-end components are separated into dedicated directories.

This supports maintainability, separation of concerns and future CI/CD development.

## 4. Implementation

The following capabilities were established:

- GitHub repository and local development workflow.
- Isolated Python execution environment.
- Initial project dependencies.
- Secure local configuration.
- Databricks workspace authentication.
- Python SDK integration.
- Remote SQL execution.

## 5. Technical challenges and resolutions

### Issue 1 — Missing GitHub CLI

The `gh` command was unavailable.

Resolution: Installed GitHub CLI using Homebrew and authenticated through the browser.

### Issue 2 — VS Code command not recognised

VS Code was installed, but its `code` command was unavailable in the terminal.

Root cause: The command-line integration had not been configured.

Resolution: Installed the VS Code shell command in the system PATH.

### Issue 3 — python-dotenv AssertionError

The initial Databricks SQL connectivity script failed when calling `load_dotenv()` from standard input.

Root cause: Automatic dotenv file discovery could not determine the calling script's location.

Resolution:

`load_dotenv(dotenv_path=".env", override=True)`

Explicit file selection resolved the error.

Lesson: Configuration file discovery can behave differently depending on the execution context.

### Issue 4 — Git pager confusion

Git displayed a long diff through its interactive pager, which was mistaken for the normal shell.

Resolution: Exited the pager and used `git --no-pager` for subsequent inspection commands.

## 6. Validation

| Validation | Result |
|---|---|
| Python virtual environment | Passed |
| Dependency consistency | Passed |
| GitHub authentication | Passed |
| Sensitive file exclusions | Passed |
| Databricks CLI authentication | Passed |
| Databricks Python SDK connectivity | Passed |
| Remote SQL execution | Passed |
| Git commit and push | Passed |

The SQL connectivity test executed:

`SELECT 1 AS connection_test`

Expected result: 1

Actual result: 1

Statement status: SUCCEEDED

## 7. Interview preparation

### Why use a virtual environment?

To isolate project dependencies and avoid conflicts with other Python applications installed on the same machine.

### Why maintain both a requirements file and a lock file?

To distinguish explicitly chosen dependencies from the precise environment required to reproduce an installation.

### Why use OAuth rather than hardcoded access tokens?

OAuth reduces the need to manage persistent secrets directly within application code and supports centrally managed authentication.

### What is the difference between the Databricks CLI and SDK?

The CLI enables command-line administration and automation, while the SDK allows Python applications to interact with Databricks services programmatically.

### How did you verify the infrastructure was working?

I progressively validated the authentication layer, Python SDK connection and SQL execution layer. The final smoke test executed a SQL statement remotely and returned the expected result.

### What engineering practices did you introduce from the beginning?

Version control, dependency isolation, reproducibility, separation of concerns, secure credential management, documentation and connectivity testing.

## 8. Deliverables

- Configured local development environment.
- Authenticated cloud data platform.
- Version-controlled project structure.
- Verified SQL connectivity.

Application repository commit: `2c37195`.