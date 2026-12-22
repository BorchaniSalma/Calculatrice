# Python DevSecOps Pipeline

[![Build, Analyze, and Docker Push](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/ci.yml)
[![Run Tests](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/test.yml/badge.svg)](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/test.yml)
[![Secret scan](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/BorchaniSalma/Calculatrice/actions/workflows/gitleaks.yml)
[![codecov](https://codecov.io/gh/BorchaniSalma/Calculatrice/branch/master/graph/badge.svg)](https://codecov.io/gh/BorchaniSalma/Calculatrice)
![Python 3.13](https://img.shields.io/badge/python-3.13-blue)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
<!-- TODO(Salma): the SonarCloud project BorchaniSalma_Calculatrice currently returns "Project not found". Once it is public on sonarcloud.io, uncomment these badges:
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=BorchaniSalma_Calculatrice&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=BorchaniSalma_Calculatrice)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=BorchaniSalma_Calculatrice&metric=coverage)](https://sonarcloud.io/summary/new_code?id=BorchaniSalma_Calculatrice)
-->

This is a template CI/CD pipeline with security checks for a Python project. Every push runs the tests with coverage, a SonarCloud quality-gate analysis and a Trivy image scan, then publishes a Docker image. Snyk watches the dependencies.

The application it ships is deliberately small: a calculator package (`calculatrice`). The pipeline is the point of the project, and you can reuse it for any Python package.

## Architecture

```mermaid
flowchart LR
    dev[Developer] -->|pull request| test
    dev -->|push to master| ci

    subgraph test["test.yml (pull requests)"]
        t1[pytest + coverage]
    end

    subgraph ci["ci.yml (push to master)"]
        c1[pytest + coverage.xml] --> c2[SonarCloud analysis]
        c2 --> c3[docker build]
        c3 --> c4[Trivy scan<br/>HIGH / CRITICAL]
        c4 --> c5[docker push]
    end

    c5 --> hub[(Docker Hub<br/>python-github-actions:latest)]
    snyk[Snyk] -. fix pull requests<br/>for requirements.txt .-> dev
```

## Features

- **Tests with coverage on every change:** pytest with `pytest-cov` covers unit tests per module and integration tests across modules. Coverage is written to `coverage.xml` with paths relative to the repo root, so SonarCloud can match them to the sources.
- **Static analysis:** a SonarCloud scan (`sonar-project.properties`) imports the coverage report.
- **Container scanning:** Trivy scans the built image for HIGH and CRITICAL vulnerabilities before it is pushed.
- **Dependency scanning:** Snyk monitors `requirements.txt` and opens fix pull requests (the `zipp` pin came from one of them). Dependabot keeps `uv.lock`, the GitHub Actions and the Docker base image up to date.
- **Secret scanning:** gitleaks runs on every push and pull request, and as a pre-commit hook.
- **Code quality:** ruff lints and formats the code in CI and in pre-commit hooks. Coverage is uploaded to Codecov.
- **Docker image:** the image is built from `python:3.13-slim` and pushed to Docker Hub as `<DOCKER_USERNAME>/python-github-actions:latest`. Running the image runs the test suite.

## Tech stack

Python 3.13 · uv · ruff · pre-commit · pytest · pytest-cov / coverage.py · Codecov · GitHub Actions · SonarCloud · Trivy · Snyk · gitleaks · Dependabot · Docker / Docker Hub

## Results

<!-- TODO(Salma): add a screenshot of a green ci.yml run and of the SonarCloud quality gate (e.g. docs/ci-run.png, docs/sonarcloud.png) -->

## How to run

### Locally

With [uv](https://docs.astral.sh/uv/) (it installs Python 3.13 if needed):

```bash
git clone https://github.com/BorchaniSalma/Calculatrice.git
cd Calculatrice
uv sync                      # creates .venv from uv.lock
uv run pre-commit install    # ruff, uv-lock and gitleaks before each commit

uv run pytest --cov=calculatrice --cov-report=term-missing --cov-report=xml
```

Or open the folder in VS Code and choose **Reopen in Container**: the dev container installs everything.

`requirements.txt` is generated from `uv.lock` (by a pre-commit hook) for the Dockerfile and Snyk. Don't edit it by hand.

Use the package from Python:

```python
from calculatrice.main import Calculator
from calculatrice.scientific import Scientific
from calculatrice.statistics import Statistics

Calculator().divide(10, 4)          # 2.5
Scientific().logarithm(8, base=2)   # 3.0
Statistics().median([1, 2, 3, 4])   # 2.5
```

### With Docker

```bash
docker build -t python-github-actions .
docker run --rm python-github-actions     # runs the test suite inside the image
```

### In GitHub Actions

| Workflow | Trigger | Steps |
|---|---|---|
| [`test.yml`](.github/workflows/test.yml) | push and pull request to `master` | `uv sync --locked`, ruff check and format check, pytest with coverage, upload to Codecov |
| [`gitleaks.yml`](.github/workflows/gitleaks.yml) | every push and pull request | gitleaks secret scan |
| [`ci.yml`](.github/workflows/ci.yml) | push to `master` | pytest with coverage, SonarCloud scan, docker build, Trivy scan, docker push, upload of README as an artifact |

To use the pipeline in your own repository, add these secrets in **Settings → Secrets and variables → Actions**:

| Secret | Used for |
|---|---|
| `SONAR_TOKEN` | SonarCloud analysis token |
| `SONAR_HOST_URL` | `https://sonarcloud.io` (or your SonarQube server) |
| `DOCKER_USERNAME` | Docker Hub user and image namespace |
| `DOCKER_PASSWORD` | Docker Hub access token |
| `CODECOV_TOKEN` | Codecov upload token (from codecov.io after adding the repository) |

Then update `sonar.projectKey` and `sonar.organization` in `sonar-project.properties`.

## Project structure

```
├── calculatrice/
│   ├── main.py              # Calculator: add, subtract, multiply, divide, average
│   ├── scientific.py        # Scientific: power, logarithm
│   └── statistics.py        # Statistics: median, standard deviation
├── tests/                   # unit tests per module + integration tests
├── .github/workflows/
│   ├── ci.yml               # test → SonarCloud → build → Trivy → push
│   └── test.yml             # tests on pull requests
├── Dockerfile
├── sonar-project.properties
├── pyproject.toml           # dependencies (uv), pytest and ruff configuration
├── uv.lock                  # locked dependency versions
├── .pre-commit-config.yaml  # ruff, uv-lock/export, gitleaks hooks
├── .devcontainer/           # one-click dev environment
├── .coveragerc              # coverage source + relative paths
└── requirements.txt         # exported from uv.lock for Docker and Snyk
```

## What I'd do next

- Make the Trivy step fail the build on HIGH/CRITICAL findings (`exit-code: 1`) and upload its SARIF report to GitHub code scanning.
- Tag images with the commit SHA as well as `latest`, and push only when the SonarCloud quality gate passes.
- Run Snyk (or `pip-audit`) as a workflow step, so the dependency scan also runs on pull requests.

## Credits

Built with Ali Doggaz, who set up the pytest and coverage configuration and the first version of the CI pipeline. <!-- TODO(Salma): confirm Ali's role and add a link to Ali's GitHub profile -->

## License

[MIT](LICENSE)
