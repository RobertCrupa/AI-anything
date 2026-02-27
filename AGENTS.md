# AGENTS

This repository is currently documentation-only. The only tracked file is
`README.md`, which explains the "YouTube to Skill" workflow and the intended
future layout. There are no build systems, tests, or code modules present.

## Source of truth and rules
- `README.md` is the authoritative guide for workflow, terminology, and
  examples.
- No Cursor rules or Copilot instructions are present (.cursor/rules,
  .cursorrules, .github/copilot-instructions.md). If you add them, reflect
  their constraints here.
- Keep this file updated whenever you add scripts, templates, or tests.

## Expected layout (from README.md)
- `SKILL.md` for the main skill specification.
- `reference.md` for deeper knowledge and patterns.
- `templates/` for output templates.
- `scripts/` for helpers like transcript extraction.
- `examples/` for good vs bad comparisons.
- Treat this layout as optional until the files actually exist.

## Command quick reference (current state)
Build
- None. No build config or package manifests are present.

Lint
- None. No lint config or tooling is present.

Test
- None. No test runner or test files are present.

Single test
- Not applicable. There are no tests or harnesses.

If you introduce code and a test runner, update this section with exact
commands. Suggested default if you adopt pytest:
- Run all tests: `python -m pytest`
- Run a single test file: `python -m pytest path/to/test_file.py`
- Run a single test case: `python -m pytest path/to/test_file.py::TestClass::test_name`

If you adopt another tool, replace the commands above.

## Installation and usage notes (from README.md)
- Skill installation: `npx skills add yfe404/youtube-to-skill`
- Python deps for transcript extraction: `pip install youtube-transcript-api yt-dlp`
- Transcript extraction (if scripts are added):
  `python scripts/extract_youtube.py "https://youtube.com/watch?v=..."`
- Optional Whisper: `pip install openai-whisper`
- Update this list if you add or change scripts.

## Documentation style
- Use Markdown with ATX headings (`#`, `##`, `###`).
- Preserve the README tone: concise, instructional, action-oriented.
- Use fenced code blocks with language tags (`bash`, `yaml`, `text`).
- Keep line length under ~100 chars where practical.
- Use ordered lists for step-by-step flows and unordered lists for facts.
- Avoid non-ASCII characters unless the file already contains them.
- Prefer explicit section names over generic "Notes."

## Skill content conventions
- Use YAML frontmatter when creating SKILL.md files.
- Frontmatter fields: `name` (lowercase-with-hyphens) and `description`
  (action verb + what + when to use).
- Explain prerequisites before procedural steps.
- Separate extract, identify, verify, transform, generate into distinct
  sections.
- Flag outdated guidance explicitly and offer safe alternatives.
- Include troubleshooting sections when common errors are mentioned.

## Verification and freshness
- Use Context7 for library documentation lookups when possible.
- Use WebFetch for official docs when Context7 coverage is limited.
- Call out version drift and ask how to proceed when tutorials are stale.
- Avoid copying deprecated commands without warnings.
- Keep skill instructions aligned with current vendor guidance.

## Quality checklist for generated skills
- Clear prerequisites, including versions and tooling.
- All commands in fenced code blocks with language tags.
- Inputs and outputs described (files created, paths, artifacts).
- Troubleshooting steps for common failure modes.
- No narrative filler; only actionable steps.
- No secrets or tokens embedded in examples.
- Provide a short verification step after major actions.

## Code style (if adding scripts or tooling)
### General
- Favor Python for scripting unless a different language is justified.
- Keep modules small and focused; one public responsibility per file.
- Keep functions short; extract helpers when logic is non-trivial.

### Imports
- Group imports: standard library, third-party, local.
- Sort alphabetically within each group.
- Avoid wildcard imports.
- Prefer absolute imports over relative when modules are packaged.

### Formatting
- Use 4-space indentation.
- Use trailing commas in multi-line literals where they improve diffs.
- Wrap long expressions with parentheses instead of backslashes.

### Types
- Add type hints for public functions and return values.
- Use `typing` primitives (`Sequence`, `Mapping`, `Iterable`) for inputs.
- Prefer `pathlib.Path` for filesystem paths.
- Avoid `Any` unless interacting with untyped third-party data.

### Naming
- Files: `snake_case.py`.
- Functions/variables: `snake_case`.
- Classes: `PascalCase`.
- Constants: `UPPER_SNAKE_CASE`.
- CLI flags: hyphenated long flags, short flags only when common.

### Error handling
- Validate external inputs early (URLs, file paths, args).
- Catch specific exceptions; avoid bare `except:`.
- Raise `ValueError` for invalid user input.
- Preserve original exceptions with `raise ... from err` when helpful.
- Exit non-zero for fatal CLI errors; surface user-friendly messages.

### Logging and output
- Prefer `logging` for non-trivial scripts.
- Send errors to stderr; keep stdout for primary outputs.
- Avoid excessive verbosity; provide a `--verbose` option if needed.

### Dependencies
- Pin or bound dependency versions in `requirements.txt` if added.
- Document new dependencies in `README.md`.
- Avoid adding heavy dependencies for small tasks.

### Testing (if introduced)
- Keep tests close to the code they validate (`tests/` or `*_test.py`).
- Use fixtures for external resources or temp files.
- Favor deterministic tests; avoid network calls unless mocked.

## Repository hygiene
- Keep generated artifacts out of version control.
- Update `README.md` and `AGENTS.md` when the workflow changes.
- Do not remove user changes unless explicitly asked.

## Agent workflow expectations
- Verify external library versions with Context7 or official docs.
- Ask for confirmation if a tutorial conflicts with current best practice.
- Prefer actionable, imperative instructions over narrative text.
