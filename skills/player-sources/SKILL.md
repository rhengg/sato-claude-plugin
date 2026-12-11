---
name: player-sources
description: Add, replace, update or remove the videos (sources) in a Sato Player, including swapping a video, switching to HLS streaming, or attaching caption tracks. Use when the user wants to change which video a Sato player plays.
---

# Manage a player's sources

A **source** is a video address inside a player. Start with `get_player` to see the current `sources`. Each one has an `id`, a video address, `media_type`, `transcripts` and `transcoded_urls`.

## Choosing the address and media type

| Video | Address | `media_type` |
|---|---|---|
| Sato video, transcoded | its `hls_url` | `application/x-mpegURL` |
| Sato video, not transcoded | its `playback_url` | `video/mp4` (or the file's real type, such as `video/webm`) |
| External link | as given | match the file type: HLS playlist (m3u8) → `application/x-mpegURL`, MP4 → `video/mp4`, WebM → `video/webm` |

To find a Sato video's addresses, use `list_videos` and `get_video` (see the `browse-library` skill).

## Add a source

Call `add_player_source` with `player_id`, the video address and `media_type`. Optionally add:

- `transcripts`: language → VTT file address, for example `{ "en": "<transcript_url>" }`.
- `transcoded_urls`: copy them from the video's `transcoded_urls`.

## Replace or update a source

- To swap the video in place, call `update_player_source` with `player_id`, `source_id` and the new video address and `media_type`. This keeps the embed and the source position.
- Any field you omit keeps its current value. You can update just the `transcripts`, for example.
- This is the right call for "replace the video in my landing-page player".

## Remove a source

`remove_player_source` is **destructive**.

1. Show which source will go (its address, and the matching video name if known).
2. If it's the player's only source, warn the user that the embed will play nothing.
3. Get a clear yes before calling it.
4. Removing a source doesn't delete the underlying video. Use the `delete-video` skill for that.

## Afterwards

Call `get_player` to confirm the change and summarise the sources now in the player.
