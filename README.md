# PHP SAST Automation

Reusable PHP static security analysis solution for GitHub Actions, based on Semgrep Community Edition.

## Features

- Automated PHP static security analysis.
- Standard Semgrep PHP rules.
- Custom SQL injection risk detection rule.
- Informational automatic scanning.
- Security checks with failure on detected findings in blocking scans.
- JSON and TXT reports saved as GitHub Actions artifacts.

## Installation

Create `.github/workflows/security.yml` in your PHP project:

```yaml
name: PHP Security Test

on: [push, pull_request, workflow_dispatch]

permissions:
  contents: read

jobs:
  security:
    uses: andriuss25/php-sast-automation/.github/workflows/security.yml@7bd44e4c945b048f668a02d48b1718ecc0a820ce # v1.0.0
```

To block merging when security checks fail, configure
`security / scan` as a required status check in your
repository branch protection settings.

## Reports

Reports are available in GitHub Actions under the
`semgrep-report` artifact.

## Technologies

- Semgrep Community Edition 1.185.0
- GitHub Actions
- Docker
- YAML

## Tested application

Barbershop:
https://github.com/andriuss25/Barbershop

## Limitations

The custom rule detects specific PHP SQL construction patterns.
A successful scan does not guarantee that the application
is free of vulnerabilities.

## Project

Cybersecurity coursework project, Kauno kolegija, 2026.

Version: v1.0.0
