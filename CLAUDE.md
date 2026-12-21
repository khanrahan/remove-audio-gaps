# Remove Audio Gaps

Autodesk Flame 2025+ Media Panel plugin (Python 3.11). It deletes the silent
gaps (segments with no name) from the audio tracks of the selected
sequences. It follows the conventions of `../continue-folder/` (see the
`flame-script-refactor` skill).

## Running things

- Tests: `.venv/bin/python -m pytest -q` (`python` is not on PATH).
- Lint: `ruff check .` (ruff is installed globally, not in `.venv`).
- `flame` only imports inside Flame, so `remove_audio_gaps.py` cannot be
  imported or run here. There is no model module, so `tests/test_version.py`
  is the only test; say so when a change touches anything it doesn't cover.
- `TODO.md` lists open questions to decide or test in Flame.

## Layout

`remove_audio_gaps.py` is a single file: the entry function
`process_selection`, its helper, the Flame menu hook, and the `TITLE` /
`VERSION_INFO` constants. It has no window, so it copies nothing from
pyflame-lib-knhn.

## Conventions

- Style is set in `pyproject.toml`: single quotes, Google docstrings, code
  lines ≤ 88, docstring lines ≤ 79.

## Leave as is

- The `remove_audio_gaps.py` module docstring is a fixed Flame script header
  and fails D205/D212/D415 (silenced with `noqa`). Don't reformat it.
  `Written by:` is spelled that way on purpose; the Logik Portal looks for
  the exact text.
- The version appears in that header, in `VERSION_INFO` and in
  `pyproject.toml`. Bump all three together, along with `Update Date`.
  `tests/test_version.py` checks they match.
