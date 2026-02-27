# Reference

This document supports the "YouTube to Skill" workflow with deeper guidance on
analysis, verification, and transformation patterns across any tutorial domain.

## Skill discovery reminders
- Skills activate when the description matches the user intent; keep it
  action-oriented and specific.
- Avoid vague names such as "video skill"; prefer precise intent like
  "youtube-to-skill".
- Descriptions should mention the source (YouTube), the outcome (skill), and
  the verification step.

## Domain identification patterns
- Tooling and libraries: watch for CLI calls, package names, or imports.
- Processes and methods: note procedural steps (setup, execution, verification,
  troubleshooting) and any required order.
- Services and platforms: note CLIs, dashboards, SDKs, and environment
  variables.
- Version signals: explicit numbers, constraints (`>=`, `==`), or dated docs.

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
