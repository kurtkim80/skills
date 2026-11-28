---
name: youtube-transcript-mining
description: Extract, clean, and structure subtitles and transcripts from YouTube video URLs into local Markdown, text, or JSON datasets. Use when mining spoken content, extracting video captions, or building transcript corpora from YouTube; do not trigger for generic video downloading unrelated to text extraction.
---

# YouTube Transcript Mining

Extract clean, deduplicated transcripts from YouTube URLs using lightweight CLI tools first, with structured browser/DOM extraction only as a fallback.

## Inspect First

Before extracting, check:

- Valid YouTube URL format (`youtube.com/watch?v=...`, `youtu.be/...`, or `youtube.com/shorts/...`)
- Available local CLI tools (`yt-dlp`, `python3`, `youtube-transcript-api` if installed in project venv)
- Target output format (plain text, timestamped Markdown, or structured JSONL for indexing/RAG) and preferred subtitle language (manual captions preferred over auto-generated)

## Extraction Workflow

1. **Fetch Video Metadata:** Retrieve video ID, title, channel, duration, and available subtitle tracks (`yt-dlp --list-subs --skip-download "<url>"`) to confirm whether manual or auto-generated tracks exist.
2. **CLI Extraction (Primary Path):**
   - Prefer `yt-dlp --write-auto-subs --write-subs --sub-langs "en,tr" --sub-format vtt --skip-download -o "%(id)s.%(ext)s" "<url>"` (adjusting `--sub-langs` to the requested language) or `youtube-transcript-api` when available.
   - Never download full video/audio streams unless transcription via Whisper/ASR is explicitly requested because no captions exist.
3. **Clean & Deduplicate Captions:** Parse `.vtt`/`.srt` output to strip WebVTT headers, styling tags (`<c>`, `</c>`, `<00:00:01.000>`), and overlapping rolling-line duplicates common in auto-captions while preserving optional `[HH:MM:SS]` section markers.
4. **Browser DOM Fallback (When CLI Fails):** If CLI extraction is blocked or captions are unavailable via CLI, inspect the live page in a browser, open the **Show transcript** panel from the description, extract timestamp/text rows cleanly, and avoid solving or bypassing anti-bot challenges/CAPTCHAs.
5. **Save With Provenance:** Save output with a sanitized filename (`<slug>-<video_id>.md` or `.jsonl`) including source URL, video title, language code, and whether the track was manual or auto-generated.

## Verification Checklist

- [ ] Output contains complete transcript from start to finish with rolling VTT duplicates removed
- [ ] Source URL, video ID, language, and caption type (`manual` vs `auto`) recorded in metadata
- [ ] Temporary `.vtt`/`.srt` raw files cleaned up unless raw artifacts were requested

## Reference

Adapted for this repository's standards with reference to `feiskyer/youtube-transcribe-skill`.
