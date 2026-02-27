# Good vs Bad Examples

## Frontmatter

Bad:

```yaml
---
name: video
description: make a skill
---
```

Good:

```yaml
---
name: youtube-to-skill
description: Transform YouTube programming tutorials into verified agent skills
---
```

## Steps and commands

Bad:

```text
So what we do is we run the thing and then it works.
```

Good:

```bash
python - <<'PY'
from youtube_transcript_api import YouTubeTranscriptApi

video_id = "VIDEO_ID"
transcript = YouTubeTranscriptApi.get_transcript(video_id)
print("\n".join(item["text"] for item in transcript))
PY
```

## Troubleshooting

Bad:

```text
If it fails, just try again.
```

Good:

```text
- `NoTranscriptFound`: captions missing; use `yt-dlp` or Whisper.
- `HTTP 429`: slow down requests or retry later.
```
