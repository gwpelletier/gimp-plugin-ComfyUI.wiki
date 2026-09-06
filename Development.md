# Development

## Setup

Use Python 3.12 for development. Python 3.10 is the supported minimum.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[test]'
```

Runtime dependencies are intentionally empty. GIMP supplies the `gi` bindings
in its embedded Python environment.

## Validation

Run the default checks before opening a pull request:

```sh
python -m pytest
python scripts/build.py
```

The build creates `dist/gimp-comfyui-<version>.zip` and removes stale archives.
Generated `build/`, `dist/`, and `*.egg-info/` content is not committed.

Integration tests are opt-in and require GIMP plus ComfyUI:

```sh
GIMP_BIN=/path/to/gimp \
COMFYUI_URL=http://127.0.0.1:8188 \
python -m pytest -m integration
```

The integration runner can discover local defaults:

```sh
python scripts/run_integration.py
```

GPU-dependent generation and cancellation flows require the workflow, image,
checkpoint, and other environment variables documented in `CONTRIBUTING.md`.

## Test boundaries

- Unit tests are deterministic and must not invoke GIMP or a network service.
- Local fake HTTP services cover ComfyUI protocol behavior.
- Integration tests cover real GIMP and ComfyUI behavior and are skipped when
  their prerequisites are not configured.
- Add tests with behavior changes and keep one production subject per unit test
  class.

## Pull requests

Use a short-lived branch named `<type>/<short-name>`, such as
`feature/inpainting-controls` or `fix/websocket-timeout`. Pull request titles
and commits use Conventional Commits, for example:

```text
feat(workflow): add checkpoint validation
fix(client): handle malformed history responses
```

The repository validates branch names, commit messages, pull request titles,
Python builds, and tests in GitHub Actions.