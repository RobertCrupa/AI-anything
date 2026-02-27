# Reference

This document supports the "YouTube to Skill" workflow with deeper guidance
on analysis, verification, and transformation patterns.

## Skill discovery reminders
- Skills activate when the description matches the user intent; keep it
  action-oriented and specific.
- Avoid vague names such as "video skill"; prefer precise intent like
  "youtube-to-skill".
- Descriptions should mention the source (YouTube), the outcome (skill), and
  the verification step.

## Technology identification patterns
- Language detection: scan for `pip`, `npm`, `cargo`, `go`, `dotnet`, or
  project file names (`package.json`, `pyproject.toml`).
- Framework detection: watch for imports, CLI commands, or config files
  (`next.config.js`, `vite.config.ts`, `django-admin`).
- Service detection: cloud provider CLIs (`aws`, `gcloud`, `az`), SDK imports,
  or environment variables.
- Version signals: `@`, `==`, `>=`, `node 20`, or explicit release notes.

## Verification playbook
1. List every library or service mentioned.
2. For each, query Context7 for API references and current setup commands.
3. If Context7 lacks coverage, fetch official docs with WebFetch.
4. Compare tutorial commands to current guidance and log differences.
5. Update instructions to modern equivalents or annotate with warnings.

## Drift handling
- Prefer updating to current commands when the new flow is clearly supported.
- If the tutorial relies on deprecated APIs, add a warning and provide the
  modern alternative.
- Ask for user confirmation when the update changes the tutorial intent.

## Transformation heuristics
- Split monologues into discrete steps with explicit outcomes.
- Every configuration change should specify the exact file and location.
- Always convert narrative error descriptions into troubleshooting items.
- Replace subjective statements with verifiable actions or checks.

## Troubleshooting catalog
- Missing captions: use `yt-dlp` auto-subs, then Whisper.
- Incomplete transcript: cross-check with chapters or comments.
- Rate limits: retry later or rotate IPs only if authorized.
- Stale commands: annotate with versions and modern replacements.

## Output validation checklist
- Frontmatter present and correct.
- Section order matches the template.
- Commands are fenced with the right language tag.
- Inputs, outputs, and artifacts are all documented.
- No secrets or tokens appear in samples.
