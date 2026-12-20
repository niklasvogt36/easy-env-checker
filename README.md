# easy-env-checker

> Lightweight Python CLI utility (e7460a) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/niklasvogt36/easy-env-checker.git
cd easy-env-checker
pip install .
```

## Usage

```bash
env-checker --input "quartz, echo, ledger"
env-checker --verbose
```

## Highlights

- Build `0.5.3` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 niklasvogt36.
