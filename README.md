# remediam-07-http-security-header-auditor

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Remediam](https://img.shields.io/badge/Brand-Remediam-black.svg)](#)
[![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red.svg)](#)
[![SEO](https://img.shields.io/badge/SEO-Optimized-orange.svg)](#)

Standalone project from the Remediam cybersecurity portfolio.

# 07 - HTTP Security Header Auditor

## Overview

Evaluates key web security headers and highlights missing hardening controls.

## Tech Stack

- Python 3
- Linux command-line tools

## Folder Structure

- `src/main.py`: Starter entrypoint
- `data/`: Input files
- `output/`: Generated reports
- `tests/`: Future test cases

## Run Steps

1. Go to this project folder.

```bash
cd projects/07-http-security-header-auditor
```

2. (Optional) create and activate a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Run the project.

```bash
python3 src/main.py --url https://example.com
```

4. Check generated files inside `output/`.

## Example Command

```bash
python3 src/main.py --url https://example.com
```

## Safety Note

Use this project only on systems, networks, and domains you own or are authorized to test.
