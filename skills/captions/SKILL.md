---
name: captions
description: Add captions, subtitles or a transcript to Sato Player videos, or turn on adaptive (HLS) streaming. Use when the user asks for captions, subtitles, a transcript, accessibility, or better streaming quality on a Sato video or player.
---

# Captions and adaptive streaming

Both features run in the background and depend on the user's plan.

## Captions or transcript

1. Find the video with `list_videos` (use `query` to search) and call `get_video`.
2. If `transcript_url` is already set, skip to step 4.
3. Call `generate_transcript` with the `video_id`, and tell the user that generation can take a few minutes. Later, call `get_video` again. The captions are ready once `transcript_url` is set.
4. To show the captions in a player:
   - Find the player and source with `get_player`. The source is the one whose video address is this video's `playback_url` or `hls_url`.
   - Call `update_player_source` with `transcripts: { "<language code>": "<transcript_url>" }`, for example `{ "en": "..." }`. Ask for the language if it isn't clear.
   - Make sure the `caption` key in the player's `premium` settings is on if the plan includes it (see the `player-styling` skill).

## Adaptive streaming (HLS)

1. Call `get_video`. If `hls_url` is set, the video is already transcoded.
2. Otherwise, call `generate_transcode`, then check `get_video` later. The video is done once `hls_url` is set.
3. Switch each player that uses this video:
   - Call `update_player_source`, setting the source's video address to the `hls_url` and `media_type` to `application/x-mpegURL`.
   - If the video has `transcoded_urls`, pass them as `transcoded_urls`.

## Notes

- Treat whether `transcript_url` and `hls_url` are set as the reliable sign of completion. Status strings vary, for example `requested`, `processing` or `onprogress`.
- If a tool says the plan lacks the feature, tell the user which feature it is and point them to the Sato dashboard to upgrade. Don't retry.
- Requesting either feature on many videos can count against plan limits, so confirm the list with the user before running bulk requests.
