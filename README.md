# smart-env-checker

> Lightweight Python CLI utility (167197) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/nolan-stewart/smart-env-checker.git
cd smart-env-checker
pip install .
```

## Usage

```bash
env-checker --input "prism| orbit| nord"
env-checker --verbose
```

## Highlights

- Build `0.3.2` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 nolan-stewart.
