[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
# Sinq GitHub Action

This action runs the [Sinq CLI](https://github.com/Veitangie/sinq) directly in your workflows via its pre-compiled container image.

## Usage

Drop this step into any `ubuntu-latest` job in your `.github/workflows/ci.yml` file:

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v6

  - name: Run Sinq
    uses: Veitangie/sinq-action@v1
    with:
      args: '-w 10 -S path/to/secrets.json tests/e2e'
```

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `args` | Arguments to pass to the `sinq` executable. | Yes | `--help` |
