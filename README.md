# core-env-checker

> Lightweight Python CLI utility (0f17ae) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/sophieschneider-hq89/core-env-checker.git
cd core-env-checker
pip install .
```

## Usage

```bash
env-checker --input "pulse; charlie; amber"
env-checker --verbose
```

## Highlights

- Build `0.6.3` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 sophieschneider-hq89.
