---
name: youtube-to-skill
description: Transform YouTube programming tutorials into verified, actionable agent skills
---

# YouTube to Skill

Turn a YouTube programming tutorial into a reliable skill by extracting the transcript,
verifying current best practices, and generating a structured `SKILL.md`.

## Prerequisites
- Python 3.10+ with `pip`.
- Dependencies: `youtube-transcript-api`, `yt-dlp` (optional: `openai-whisper`).
- Access to Context7 and WebFetch (or equivalent tooling) for up-to-date docs.
- Ability to write output files in the current workspace.

Install dependencies when needed:

```bash
pip install youtube-transcript-api yt-dlp
```

Optional Whisper fallback:

```bash
pip install openai-whisper
```

## Inputs
- YouTube URL for a single tutorial video.
- Optional language preference (default: English).
- Optional transcript or notes if captions are missing.

## Outputs
- A generated `SKILL.md` containing verified, imperative instructions.
- Optional supporting files: `reference.md`, `templates/skill_template.md`,
  `examples/good_vs_bad.md`.

## Extract
1. Extract the video ID from the URL.
2. Attempt to fetch captions with `youtube-transcript-api`.
3. If captions are unavailable, fall back to `yt-dlp` or Whisper.

Example caption fetch:

```bash
python - <<'PY'
from youtube_transcript_api import YouTubeTranscriptApi

video_id = "VIDEO_ID"
transcript = YouTubeTranscriptApi.get_transcript(video_id)
print("\n".join(item["text"] for item in transcript))
PY
```

Example `yt-dlp` fallback:

```bash
yt-dlp --skip-download --write-auto-sub --sub-lang en "https://youtube.com/watch?v=..."
```

If all caption methods fail, run Whisper on downloaded audio and note that the
transcript is machine-generated.

## Identify
Scan the transcript to identify:
- Languages and versions.
- Frameworks and libraries.
- APIs, cloud services, and CLIs.
- Tooling commands, configuration files, and environment variables.

Capture each technology with any version mentioned and the context where it is
used (setup, build, runtime, deployment).

## Verify
1. For each library or framework, use Context7 to fetch current documentation.
2. If Context7 coverage is missing, use WebFetch to retrieve official docs.
3. Compare tutorial commands to current docs and mark any drift.
4. Ask the user how to handle drift (update, warn, or skip) when unclear.

Always prefer current, supported guidance and explicitly note any deviations
from the tutorial.

## Transform
Convert narrative video content into imperative instructions. Use this mapping:

| Video phrasing | Skill output |
| --- | --- |
| "So what we do is..." | Direct step with a command or action |
| "You'll notice this error..." | Troubleshooting item with cause/fix |
| "Make sure you have..." | Prerequisites bullet |
| "Then we create a file..." | Explicit file creation step |

Remove filler phrases and keep each step actionable and verifiable.

## Generate
1. Start from `templates/skill_template.md` if present.
2. Fill in the frontmatter with a clear `name` and `description`.
3. Populate sections: prerequisites, inputs/outputs, extract, identify,
   verify, transform, generate, troubleshooting, verification.
4. Include all commands in fenced code blocks with language tags.
5. Add a short verification step after major actions.

## Troubleshooting
- `NoTranscriptFound`: captions missing; use `yt-dlp` or Whisper.
- `TranscriptsDisabled`: video blocks captions; document the limitation.
- `HTTP 429` or rate limits: slow down requests or retry later.
- Transcript mismatch with video: note timestamps or request another source.

## Verification
- Ensure `SKILL.md` includes all required sections and frontmatter.
- Confirm commands are current by checking the latest docs.
- Read the output once as if executing it and remove any ambiguity.

## Quality checklist
- Prerequisites and versions are explicit.
- Inputs and outputs are clearly stated.
- All commands are fenced and labeled.
- Outdated guidance is updated or flagged.
- Troubleshooting covers common failure modes.
- No secrets or tokens appear in examples.
