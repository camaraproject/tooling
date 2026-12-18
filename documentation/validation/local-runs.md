# Local validation runs

You can run CAMARA Validation on your own machine against a clone of your API repository, before you push or open a pull request.

## What you need

- Git, Python, and Node.js with npm. CI uses the `PYTHON_VERSION` and `NODE_VERSION` set in the [validation workflow](../../.github/workflows/validation.yml).
- A local clone of your API repository.

## Set up the tooling once

1. Look up the tag that API repositories currently use, under [Release Information](../../README.md#release-information) in the tooling README.
2. Clone the tooling repository at that tag and install the dependencies. Replace `<tag>` with the tag from step 1.

```bash
git clone --branch <tag> https://github.com/camaraproject/tooling.git
cd tooling
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm ci --prefix validation
```

On Windows, either follow these steps unchanged in [WSL](https://learn.microsoft.com/windows/wsl/install), or use PowerShell and replace the two `.venv` lines with:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If a PowerShell run reports `Spectral CLI not found`, the tag does not support Windows directly yet. Use WSL in that case.

To update later, run the following in the `tooling` directory, then repeat the two install commands:

```bash
git fetch --tags --force
git checkout <tag>
```

`--force` is needed because the tag can move to a newer commit.

## Run it

In the `tooling` directory, with the virtual environment active:

```bash
python validation/scripts/validate_local.py <path-to-your-api-repository> --out <output-directory>
```

The run checks the files as they are in your clone, using the checked-out branch and the repository's `release-plan.yaml`. `--out` is optional; without it, the results go to a new temporary folder.

## Where to see the report

The terminal shows the result and the problems per file, with line, severity, and rule code. The last line names the folder with `summary.json`, `findings.json`, and `findings.tsv`: `<output-directory>/diagnostics`.

| Exit code | Meaning |
|---|---|
| `0` | Pass, or advisory result |
| `1` | Fail: there are blocking problems |
| `2` | The run itself did not complete |

## How this differs from a pull-request run

- A local run has no pull-request context. Rules that depend on the base branch or on a Release PR do not report anything.
- It uses the tooling version you checked out, which can be older than the one CI uses.
- The pull-request check remains the authoritative result.

## Related

- [Validation problem messages](problem-messages.md)
- [Validation FAQ](faq.md)
- [Manual validation runs](manual-runs.md) — run validation on GitHub instead
