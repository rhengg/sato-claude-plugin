---
name: browse-library
description: Find and look up Sato Player videos and players, such as searching by name, listing recent uploads, or showing a video's links and processing status or a player's settings and sources. Use when the user asks what videos or players they have, or for details on a specific one.
---

# Browse the Sato library

## Finding things

- **Videos:** use `list_videos`. **Players:** use `list_players`. Both are newest first.
  - `query` is a case-insensitive substring match on the name. Try a shorter or partial name if the full one finds nothing.
  - `limit` defaults to 50 and can go up to 200. Use `offset` for paging.
  - `total` is the full number of matches. If it's larger than what you received, say so, and fetch more pages only if the user needs them.
- If several items match, show them with name, ID and created date, and let the user pick. Never guess between them.

## Details

- `get_video` returns:
  - `playback_url`: the original file.
  - `hls_url`: adaptive streaming, present once transcoded.
  - `transcoded_urls`
  - `transcript_url`
  - `transcoding_status` and `transcription_status`
  - `size_mb` and `bandwidth_mb`
- `get_player` returns:
  - Name, `version` and `aspect_ratio`.
  - `embed_url`.
  - The full `config`.
  - `sources`, each with an `id`, the video address, `media_type`, `transcripts` and `transcoded_urls`.

## Presenting results

- Use a compact table:
  - Videos: name, size, created, and status (processed or captions ready).
  - Players: name, aspect ratio, source count, updated date.
- Show sizes over 1024 MB as GB.
- Put IDs in code formatting so the user can copy them.
- To find which players use a video:
  1. Call `get_player` for each player.
  2. Match its source addresses against the video's `playback_url`, `hls_url` and `transcoded_urls`.

These tools only read data. Video and player tools need an active subscription. If that's the problem, point the user to the Sato dashboard.
