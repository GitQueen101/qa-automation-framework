# qa-automation-framework

Dockerized Playwright test suite with GitHub Actions CI pipeline.

![CI](https://github.com/GitQueen101/qa-automation-framework/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

## Overview

A production-ready test automation framework built with Python and Playwright. Tests run inside Docker containers and are triggered automatically via GitHub Actions on every push and pull request.

## Tech Stack

- Python 3.11
- Playwright (browser automation)
- Docker + Docker Compose (containerized runner)
- GitHub Actions (CI pipeline)
- pytest (test runner)

## Project Structure

```
qa-automation-framework/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI pipeline
├── tests/
│   ├── conftest.py         # Shared fixtures and browser setup
│   ├── test_login.py       # Login flow tests
│   └── test_navigation.py  # Navigation tests
├── pages/
│   └── base_page.py        # Page Object Model base class
├── Dockerfile              # Container definition for test runner
├── docker-compose.yml      # Local orchestration
├── requirements.txt        # Python dependencies
└── README.md
```

## How to Run

**Locally with Docker:**
```bash
docker compose up --build
```

**Locally without Docker:**
```bash
pip install -r requirements.txt
playwright install
pytest tests/ -v
```

## CI/CD Pipeline

Every push to `main` or any pull request triggers:
1. Build the Docker image
2. Run all Playwright tests inside the container
3. Publish test results

---

Part of the [GitQueen101 DevOps portfolio](https://github.com/GitQueen101).
