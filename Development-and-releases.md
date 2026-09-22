Use the [checkout setup](Getting-started#build-from-the-checkout) to install the framework and development extras. The normal test suite runs offline.

## Local checks

From the repository root on Windows:

```powershell
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe -m ruff check .
.venv\Scripts\python.exe -m ruff format --check .
.venv\Scripts\python.exe -m mypy
cargo fmt --manifest-path native/Cargo.toml --check
$env:PYO3_PYTHON = (Resolve-Path .venv\Scripts\python.exe).Path
cargo clippy --manifest-path native/Cargo.toml --locked -- -D warnings
```

On Linux and macOS, use `.venv/bin/python` and set `PYO3_PYTHON` to that interpreter before running Clippy. Mypy checks the package modules, including function bodies without explicit annotations.

For local Python coverage, add `--cov=skribblpy --cov-branch` to pytest. Subprocess coverage is enabled so CLI tests contribute too. Rust coverage isn't part of that Python report.

Core code lives in [src/skribblpy](https://github.com/skribblpy/skribblpy/tree/master/src/skribblpy), image routines in [native/src](https://github.com/skribblpy/skribblpy/tree/master/native/src), and validation tools in [validation](https://github.com/skribblpy/skribblpy/tree/master/validation). Rebuild with `maturin develop --release` after changing Rust code.

## Check a release build locally

Install the release tooling and keep generated artifacts outside the checkout:

```powershell
.venv\Scripts\python.exe -m pip install '.[release]'
.venv\Scripts\python.exe -m maturin build --release --locked --sdist --compatibility pypi --out ..\skribblpy-release\dist
.venv\Scripts\python.exe -m validation.release check --artifacts ..\skribblpy-release\dist --work-directory ..\skribblpy-release\checks --full-suite
```

Pass exactly one wheel for the current platform and one source archive to the validator. It checks metadata and packaged files, creates clean core/image/CLI environments, verifies imports come from the installed wheel, and runs the source archive's tests against that wheel.

Dependency installation needs network access. Temporary environments are removed afterward. The work directory keeps `validation.json` with artifact hashes and, with `--full-suite`, a `coverage.xml` report.

## What CI does

The reusable [Tests workflow](https://github.com/skribblpy/skribblpy/actions/workflows/tests.yml) runs on pull requests, pushes to `master`, manual dispatch, and calls from Release. Each job in its three-platform test matrix runs Ruff, mypy, and Rust checks before building and validating Windows x64, Linux x64, and macOS Intel wheels.

Each wheel is built from a source archive and tested in clean environments with branch and subprocess coverage. Successful jobs retain `python-distributions-*` and `validation-*` artifacts for 14 days. The combined distribution set contains three wheels and one source archive from the Linux job.

## Publishing

The [Release workflow](https://github.com/skribblpy/skribblpy/actions/workflows/release.yml) runs when a GitHub release is published. It calls Tests first, then publishes the validated distributions to PyPI for a stable release. Prereleases and manual Release runs validate without publishing.

Before the first publication, configure a [PyPI trusted publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/) with:

| Field | Value |
| --- | --- |
| Repository owner | `skribblpy` |
| Repository | `skribblpy` |
| Workflow filename | `release.yml` |
| Environment | `pypi` |

Create the corresponding `pypi` environment in GitHub. Trusted publishing uses OIDC, so the workflow doesn't need a stored PyPI API token.

Keep the version in `pyproject.toml` and `native/Cargo.toml` in sync. A release tag must match them, for example `v0.1.0`. Publish a stable GitHub release on the intended tag when you're ready for the validated artifacts to go to PyPI.

## Licensing

The framework uses the [MIT license](https://github.com/skribblpy/skribblpy/blob/master/LICENSE). Keep the dither-algorithm attributions in [quantize.py](https://github.com/skribblpy/skribblpy/blob/master/src/skribblpy/images/quantize.py) and bundled Rust dependency notices in [_native_licenses.json](https://github.com/skribblpy/skribblpy/blob/master/src/skribblpy/_native_licenses.json) with distributed code.
